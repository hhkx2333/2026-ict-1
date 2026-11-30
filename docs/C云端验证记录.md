# 校准阅卷 C 模块云端验证

2026 年 11 月 30 日，在华为云 Flexus X 云服务器上部署了校准阅卷，应用源码版本为 `fd39727974cb70f4cfe114517a3ba14578c153e1`。应用、后台 Worker、PostgreSQL 和 Redis 分别运行在同一台 Ubuntu 24.04 云服务器的 Docker 容器里。工作台端口绑定在服务器本机，通过 SSH 转发访问。

## 本次结果

- **基础服务。** Docker 运行测试通过。Docker Hub 拉取超时后使用 Amazon ECR Public 的 Python、PostgreSQL、Redis 镜像。第一次构建的 pip 安装没有找到锁定版 `greenlet==3.5.6`，随后以预下载的 Linux x86_64、CPython 3.12 wheel 构建通过。数据库迁移完成，Web、Worker、PostgreSQL 和 Redis 均通过健康检查。
- **批次 1，合成回放。** 工作台导入演示课程 Q01 的 3 份合成答案。后台处理了 2 份待复核结果和 1 份预设的模拟失败。管理员保存了 `SYNTHETIC-A001` 的试验复核，确认分为 **3 / 8**，复核记录编号为 1。
- **导出。** [试验记录 CSV](evidence/2026-11-30/试验记录.csv) 含 1 条 `SYNTHETIC-A001` 的记录，规则为 `synthetic-v1`。[教师确认成绩 CSV](evidence/2026-11-30/教师确认成绩.csv) 只有表头。两个文件均来自批次 1。
- **批次 2，真实 MaaS。** 开启实时模型服务后，对同一份合成答案创建了任务 4。`deepseek-v4.1-flash-1017` 给出建议分 **3 / 8**，分项为 2、1、0、0。R3 和 R4 标记为缺少相关内容。记录显示 `structured-grading-v2`、`attempts: 2`、`validation_errors: []`，结果进入待复核。原始截图为 [评分详情](evidence/2026-11-30/云端MaaS-任务4-评分结果.png) 和 [模型调用记录](evidence/2026-11-30/云端MaaS-任务4-调用记录.png)。

这次验证覆盖了应用上云、云端合成回放、试验复核与导出，以及单份合成答案的真实模型调用。正式规则发布、教师正式确认、实际学生数据评测和公开 HTTPS 访问仍待验证。码道 IDE 已安装，`auto-deploy` 的 ZIP 导入仍失败，CodeArts 技能部署尚未完成。

## 复现单机部署

以下配置将已使用的镜像地址、离线构建和 MaaS 开关整理为独立文件，便于在团队环境复现。请在具备 Docker、Buildx 和 Compose v2 的 Linux x86_64 服务器上从仓库根目录执行。现有部署使用的 Compose 项目名为 `ict-grading`，已有环境应继续使用原 `.env` 和 PostgreSQL 数据卷。

1. 在可以访问 PyPI 的 **Linux x86_64、Python 3.12** 环境中下载锁定的 wheel，再将整个 `wheelhouse/` 放到部署用的仓库根目录。

   ```sh
   python3.12 -m pip download --only-binary=:all: -r requirements.lock.txt -d wheelhouse
   ```

2. 新部署时创建仅部署用户可读取的 `.env`，为 PostgreSQL 设置随机密码。已有 `.env` 时使用现有配置。

   ```sh
   if [ ! -e .env ]; then
     (umask 077; set -C; db_password=$(openssl rand -hex 32) && printf 'POSTGRES_PASSWORD=%s\n' "$db_password" > .env)
   fi
   ```

3. 构建本地镜像，启动并执行就绪检查。

   ```sh
   docker buildx build --load -f deploy/ecs/Dockerfile.offline -t ict-grading:fd39727-ecs .
   docker compose -f compose.yaml -f deploy/ecs/compose.images.yaml -f deploy/ecs/compose.offline.yaml \
     up -d --no-build --wait web worker
   curl -fsS http://127.0.0.1:18065/health/ready
   ```

4. 在自己的电脑上通过 SSH 转发访问工作台。保持连接打开，在本机浏览器打开 `http://127.0.0.1:18066/`。

   ```sh
   ssh -o ExitOnForwardFailure=yes -N -L 127.0.0.1:18066:127.0.0.1:18065 user@your-ecs-host
   ```

   在首次演示前，参照 [C 交付说明](C交付与部署说明.md) 创建管理员和导入合成题。运行 `docker compose exec` 时沿用第 3 步的三个 `-f` 参数。

## 开启真实 MaaS 试验

用服务端账号创建权限为 `600` 的 `secrets/ecs-maas.env`。这个文件只注入 Worker，其中的密钥由部署者在服务器填写。示例值如下。

```dotenv
GRADING_ENDPOINT=https://api.modelarts-maas.com/v2/chat/completions
GRADING_MODEL=deepseek-v4.1-flash-1017
GRADING_API_KEY=REPLACE_ON_SERVER
```

追加 MaaS 配置后重新启动 Web 和 Worker，核对返回的 `live_model` 为 `true`。

```sh
docker compose -f compose.yaml -f deploy/ecs/compose.images.yaml -f deploy/ecs/compose.offline.yaml \
  -f deploy/ecs/compose.maas.yaml up -d --no-build --wait web worker
curl -fsS http://127.0.0.1:18065/health/ready
```

配置就绪后，在演示课选择一份合成答案、真实模型和草案试验，确认外部处理及可能发生的费用，再创建任务。打开批次详情核对任务状态、分项、原文引文和模型调用记录。
