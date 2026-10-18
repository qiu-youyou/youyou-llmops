# 单服务器生产部署：Nginx、前端、Flask API 与 Celery

从仓库根目录操作，服务器需要 Docker Engine 和 Docker Compose v2。入口 Nginx 通过 `https://llmops.qiuyouyou.cn` 提供前端与 API，HTTP 80 自动重定向到 HTTPS 443。

## 服务与配置位置

`compose.prod.yaml` 包含 `llmops-nginx`、`llmops-web`、`llmops-api`、`llmops-celery`、`postgres`、`redis`、`weaviate`。API 与 Celery 使用同一个 `llmops-api/Dockerfile` 和 `docker/entrypoint.sh`，由环境变量 `MODE` 选择进程。入口使用 `exec`，容器停止信号能传给 Gunicorn/Celery。

| 文件 | 用途 |
| --- | --- |
| 根目录 `.env` | Compose 插值：项目名、数据服务凭证 |
| `llmops-api/.env` | API/Celery 通过 `env_file` 读取的公共应用配置，默认 `MODE=api` |
| `llmops-api/.env.celery` | Celery 后加载的覆盖文件：`MODE=celery`、并发和日志级别 |
| `nginx/nginx.conf` | 入口 Nginx 主配置与 Docker DNS |
| `nginx/proxy.conf` | 通用代理请求头和超时 |
| `nginx/conf.d/default.conf` | `/` 与 `/api/` 分流、SSE 和上传配置 |
| `nginx/ssl/` | 服务器单独上传的域名证书链和私钥，只读挂载，不提交 Git |

API/Celery 通过 `env_file` 加载应用配置，并由 Compose 的 `environment` 显式覆盖生产资源参数：API 使用 1 个 `gthread` worker、8 个线程，Celery 使用 1 个 prefork 子进程，两者关闭 SQL 详细日志。`environment` 优先于 `env_file`，因此旧环境文件中的多 worker 或 `SQLALCHEMY_ECHO=True` 不会覆盖这些设置。数据库、Redis、模型供应商等公共设置仍只维护一份。

只有入口 Nginx 发布宿主机 `80:80` 和 `443:443`，80 使用 308 重定向到固定域名的 HTTPS 地址，保留请求方法、路径和查询参数。HTTPS 的 `/` 转发到 `llmops-web:3000`，前端容器内的 Nginx 提供静态文件与 Vue 路由回退；`/api/` 转发到 `llmops-api:5001`，去掉 `/api/` 前缀，例如 `/api/apps` 到达 Flask 时为 `/apps`。TLS 在入口 Nginx 终止，内部代理继续使用 HTTP，并通过 `X-Forwarded-Proto: https` 传递入口协议。API、前端和数据服务均不发布宿主机端口。

Compose 将前端构建参数 `WEB_API_BASE_URL` 固定为 `/api`，浏览器通过同一地址访问页面和 API。服务器根目录 `.env` 中旧的 `WEB_API_BASE_URL` 已不参与生产构建，可删除。Vite 在构建时写入这个地址，升级到本配置时必须重建前端镜像。

API 代理关闭响应缓冲和压缩，保留 SSE 逐段传输；读取超时为相邻两次上游读取之间的 600 秒，不是整个会话时长。上传请求上限为 20 MiB，为后端 15 MiB 文件限制留出 multipart 开销。上游使用 Docker DNS 动态解析，重建 API/前端容器后会刷新地址。动态解析配置要求 Nginx 1.27.3 或更新版本，入口使用 `nginx:stable-alpine`。

## 内存与前端加载优化

生产进程数固定在 `compose.prod.yaml` 中，避免每个 API worker 分别导入重型 Python 依赖、后续分别加载嵌入模型。线程共享同一进程内的服务；这不代表 CPU 密集任务可以无限并发。Celery 保留单 prefork 子进程，避免修改任务池行为。

`llmops-web/nginx.conf` 为带内容哈希的 `/assets/` 设置一年 immutable 缓存，缺失资源返回 404；首页和 Vue 路由回退使用 `Cache-Control: no-cache` 重新验证，避免缓存旧 HTML。只在前端静态服务启用 gzip，API/SSE 的关闭压缩和缓冲设置保持不变。Cloudflare 可继续按边缘策略使用 Brotli 或其他编码。

应用这些配置会重建 API/Celery/前端容器，应在没有进行中的流式对话和索引任务时执行：

```bash
docker compose -f compose.prod.yaml build llmops-web
docker compose -f compose.prod.yaml up -d --no-deps llmops-api llmops-celery llmops-web
```

后端仅改变容器环境变量，无需重建 API 镜像；只执行 `restart` 不会应用新的环境变量。前端 Nginx 配置打包在镜像内，因此需要先构建前端。若镜像构建失败，先解决构建错误，不要继续部署。以上命令不重建数据库、Redis、Weaviate 或 Tunnel。

部署后检查 `docker compose -f compose.prod.yaml ps` 和 `docker stats --no-stream`，对比 API 内存，并验证页面、流式对话、停止生成、检索与文档入库。观察任务峰值后再调整 Docker Desktop 内存上限，不要先给模型和文档处理容器设置过低的硬限制。常规并发响应与模型加载峰值需要实际验证，不能用空闲内存代替。

## 品牌重命名与现有部署

项目品牌和包名统一为 Youyou LLMOps。根目录 `.env.example` 使用 `PROJECT_NAME=youyou-llmops`；dev/prod Compose 在未提供该变量时也使用此默认值，生产镜像名称为 `youyou-llmops-api:0.1.0` 和 `youyou-llmops-web:0.1.0`。已有 `.env` 的显式值仍优先，因此升级代码不会自动重命名正在运行的容器。后端示例中的 `LANGSMITH_PROJECT` 也已更新为 `youyou-llmops`。

现有服务器先保留原部署目录、Compose 项目名及 `PROJECT_NAME`，完成代码升级。若要切换容器和镜像名称，安排停机窗口：在原目录、使用原 Compose 项目名停止旧服务（不要加 `-v`），再自行将根目录 `.env` 的 `PROJECT_NAME` 设置为 `youyou-llmops`，使用 `docker compose -p youyou-llmops -f compose.prod.yaml up -d --build` 启动，并验证服务健康。项目名由 `-p`、`COMPOSE_PROJECT_NAME` 或目录名决定，`PROJECT_NAME` 仅用于本仓库的镜像和容器命名。

当前数据使用相对路径绑定挂载；切换名称时必须继续使用原来的 `volumes/` 数据目录。移动仓库后需先确认数据目录完整，避免从空目录启动数据库。此次重命名不会迁移服务器文件、数据或正在运行的容器。

## 1. 在服务器编写环境文件

模板仅供参考；自行在服务器编写文件，不要提交密钥。如果文件还不存在，可复制：

```bash
cp .env.example .env
cp llmops-api/.env.example llmops-api/.env
cp llmops-api/.env.celery.example llmops-api/.env.celery
chmod 600 .env llmops-api/.env llmops-api/.env.celery
```

根目录 `.env` 填写 `PROJECT_NAME`、`POSTGRES_USER`、`POSTGRES_PASSWORD`、`REDIS_PASSWORD`、`WEAVIATE_API_KEY`。后端 `.env` 配齐 JWT、COS、所选模型供应商等业务配置，并改为：

```dotenv
FLASK_ENV=production
FLASK_DEBUG=0
MODE=api
MIGRATION_ENABLED=false
LLMOPS_BIND_ADDRESS=0.0.0.0
LLMOPS_PORT=5001
SERVER_WORKER_AMOUNT=1
SERVER_WORKER_CLASS=gthread
SERVER_THREAD_AMOUNT=8
GUNICORN_TIMEOUT=600
SQLALCHEMY_ECHO=False
SQLALCHEMY_DATABASE_URI=postgresql://admin:替换为数据库密码@postgres:5432/llmops?client_encoding=utf8
REDIS_HOST=redis
REDIS_PASSWORD=替换为Redis密码
WEAVIATE_HTTP_HOST=weaviate
WEAVIATE_GRPC_HOST=weaviate
WEAVIATE_API_KEY=替换为Weaviate密钥
HF_HUB_OFFLINE=1
TRANSFORMERS_OFFLINE=1
LANGSMITH_TRACING=false
```

数据库 URL 中的用户名和密码，以及 Redis/Weaviate 凭证，必须与根目录 `.env` 一致。数据库密码若含 URL 特殊字符，需要 URL 编码；可使用 `openssl rand -hex 32` 生成无此问题的随机值。JWT 必须替换开发模板中的 `dev-secret`。无需自建 OpenAI 网关时，删掉空的 `OPENAI_API_BASE` 配置。

服务器 `llmops-api/.env.celery` 使用：

```dotenv
MODE=celery
MIGRATION_ENABLED=false
CELERY_WORKER_CLASS=prefork
CELERY_WORKER_AMOUNT=1
CELERY_LOG_LEVEL=INFO
```

API 保持一个 Gunicorn worker：现有 Agent/SSE 队列在进程内，不支持多 API 进程共享。并发请求由 `gthread` 线程处理。Celery 从一个 prefork 子进程开始，避免多份嵌入模型占用过多内存。修改 `LLMOPS_PORT` 时也要同步 Compose 的 `expose` 和 `nginx/conf.d/default.conf` 中的 API 上游端口。

Celery 的 `broker_url` 和 `result_backend` 使用 `REDIS_USERNAME`、`REDIS_PASSWORD` 构造认证信息，并对 URL 中的凭证进行编码。当前 Compose 的 Redis 使用默认用户密码认证，保持 `REDIS_USERNAME=` 即可；只有在 Redis 中配置了命名 ACL 用户时才填写对应用户名。用户名和密码均为空时，URL 不包含认证信息。

## 2. 构建并启动数据服务

### 下载镜像源

项目已分别配置以下来源；APT、Python 包、Node 包和 Docker 镜像是独立的下载链路，设置其中一种不会加速其他下载。

| 下载内容 | 配置位置与来源 |
| --- | --- |
| Python 包 | `llmops-api/pyproject.toml` 默认清华 PyPI；`uv.lock` 的包下载地址也已切换 |
| PyTorch / torchvision | Linux 使用上海交大 PyTorch CPU 镜像，分别锁定 `2.10.0+cpu` / `0.25.0+cpu`；其他平台沿用清华 PyPI |
| uv 工具 | 后端 Dockerfile 通过清华 PyPI 安装固定 `uv==0.12.5`，不再拉取 GHCR 的 uv 镜像 |
| Debian 系统包 | 后端 Dockerfile 的构建与运行阶段均使用清华 Debian 镜像 |
| npm/pnpm 包与 pnpm 工具 | 前端 Dockerfile 的 `npm_config_registry` 与根目录 `pnpm-workspace.yaml` 的 `registry` 均设置为腾讯云 npm 镜像 |
| Docker Hub 镜像 | 腾讯云服务器使用 `docker/daemon.json.example` 中的内网加速地址 |
| Hugging Face 模型 | 后端镜像设置 `HF_ENDPOINT=https://hf-mirror.com`，仍需显式关闭离线模式后下载模型 |
| spaCy `en-core-web-sm` 模型 wheel | 保留固定版本的 GitHub 官方下载地址与 SHA256；PyPI 镜像不会代理这个 URL |

uv 锁文件由 `uv lock` 生成，记录下载地址、版本和 SHA256；`--frozen` 直接使用锁文件，不要手工修改校验值。Linux 采用 CPU 版 PyTorch 与 torchvision，移除 CUDA/NVIDIA/Triton 依赖，其他依赖版本不变。Linux x86_64、Python 3.11 的 torch 与 torchvision wheel 合计约 182 MiB，原 GPU 相关包约 3.8 GiB；这不是全部 Python 依赖或最终镜像的大小。此部署配置适用于没有 NVIDIA GPU 的服务器；需要 CUDA 时应重新配置 PyTorch 源并生成锁文件。后端 uv 与 pip 使用 BuildKit 缓存挂载，依赖层重新构建时可复用已下载的包。

在腾讯云服务器上首次配置 Docker 加速时，从仓库根目录执行：

```bash
sudo python3 scripts/configure-docker-mirror.py
sudo dockerd --validate --config-file /etc/docker/daemon.json
sudo systemctl restart docker
sudo sh scripts/pull-production-images.sh
```

配置脚本将镜像地址合并到服务器 `/etc/docker/daemon.json`，保留原有其他配置和镜像地址，修改前生成权限为 `600` 的备份；再次执行不会重复添加。修改镜像地址只需编辑 `docker/daemon.json.example`。Docker 重启会影响已有容器，应在首次构建前或维护时执行。脚本没有被应用到开发电脑或远程服务器，需在服务器执行以上命令。

预拉取脚本从 Compose 与两个 Dockerfile 读取镜像名称和版本，通过腾讯云内网代理拉取并保留原标签；其中包括 Weaviate 的 `cr.weaviate.io` 标签。API/web 的本地构建标签会跳过，任何拉取失败都会停止。此步骤也避免显式指定 `cr.weaviate.io` 的镜像绕过 Docker Hub 加速配置。内网地址只适用于腾讯云服务器，不要配置到普通本地电脑。

默认 Docker builder 使用 Docker Engine 的镜像设置；自行创建的 `docker-container` BuildKit builder 还需单独配置 registry mirror。模型镜像不会代理 GitHub、tiktoken、NLTK 或 Unstructured 内置下载地址。spaCy 官方 wheel 如果下载超时，可在可联网的机器构建镜像后导入服务器，或使用已准备好的构建缓存。

镜像地址依据 [清华 PyPI 说明](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/)、[腾讯云软件源说明](https://cloud.tencent.com/document/product/213/8623) 与 [HF-Mirror 使用说明](https://hf-mirror.com/) 配置；Docker Hub 加速的范围见 [Docker 文档](https://docs.docker.com/docker-hub/image-library/mirror/)。实际下载速度以服务器网络为准。

### 构建与启动

```bash
docker compose -f compose.prod.yaml config --quiet
docker compose -f compose.prod.yaml build llmops-api llmops-web
docker compose -f compose.prod.yaml up -d postgres redis weaviate
docker compose -f compose.prod.yaml ps
```

API/Celery 等待 PostgreSQL 和 Redis 健康检查通过；Weaviate 目前只等待容器启动，不代表其就绪。构建需要下载基础镜像、系统包和锁文件中的 Python/Node 依赖。后端按 `uv.lock` 安装 CPU 版 PyTorch，仍需安装文档解析、OCR、Office 和其他 Python 依赖，首次构建时间取决于网络、CPU 和磁盘速度。

后端 Dockerfile 在构建阶段和运行阶段的 `apt-get update` 前，将 Debian 普通源和安全更新源切换到清华镜像，保留 Bookworm 套件和签名校验配置，不修改宿主机 APT 源。正在运行的构建不会自动加载修改；更新服务器上的 Dockerfile、`pyproject.toml` 和 `uv.lock` 后停止原构建，再执行上面的 build 命令，无需添加 `--no-cache`。前端 Dockerfile 的 npm 镜像变更也需要重新构建前端。

如果服务器正在运行旧的 CUDA 依赖构建，先按 `Ctrl+C` 停止，更新服务器上的 `llmops-api/pyproject.toml` 和 `llmops-api/uv.lock`，再从仓库根目录执行：

```bash
sudo docker compose --progress plain -f compose.prod.yaml build llmops-api
sudo docker compose -f compose.prod.yaml up -d --pull never
```

API 与 Celery 共用 `youyou-llmops-api:0.1.0` 镜像，构建 API 一次即可供两者使用；已完成的前端镜像可复用。`--progress plain` 输出完整构建日志，不需要 `--no-cache`，也不要清理构建缓存。新日志应安装 `torch==2.10.0+cpu` 和 `torchvision==0.25.0+cpu`，不再出现 `nvidia-*` 或 `triton`。此命令假定其他服务镜像已在本地；缺少镜像时先执行上面的预拉取脚本。

PyTorch CPU 源配置参考 [uv 官方说明](https://docs.astral.sh/uv/guides/integration/pytorch/) 与 [上海交大镜像说明](https://mirrors.sjtug.sjtu.edu.cn/docs/pytorch-wheels)。

数据库沿用 `./volumes/postgres/data`，Redis 使用 `./volumes/redis/data`，Weaviate 使用 `./volumes/weaviate`。API/Celery 共享宿主机 `./volumes/app/storage` 日志/缓存目录和 `./volumes/app/embeddings` 模型目录。后端以 UID/GID `10001` 的非 root 用户运行；首次部署在运行应用命令前创建可写目录：

```bash
sudo install -d -m 0755 -o 10001 -g 10001 volumes/app/storage volumes/app/embeddings
```

如果导入已有数据，需保证这两个目录中的文件也对该用户可读写。

## 3. 准备嵌入模型并迁移数据库

**首次使用助手聊天、知识库检索或文档索引前，必须准备完整的嵌入模型缓存。** 模型不提交 Git，Docker 构建也会排除本地 `llmops-api/internal/core/embeddings/`。克隆工程、构建镜像和启动服务都不会自动下载模型。

`EmbeddingsService` 设置了 `local_files_only=True`，只加载本地文件；模型采用懒加载，因此 API/Celery 启动成功不代表模型可用。需要准备两个仓库：

- `Alibaba-NLP/gte-multilingual-base`：模型权重、配置和分词器。
- `Alibaba-NLP/new-impl`：模型配置引用的自定义 Python 实现。只下载其中一个仓库仍可能加载失败。

生产 Compose 将宿主机目录挂载给 API 和 Celery：

| 位置 | 模型缓存目录 |
| --- | --- |
| 服务器仓库根目录下 | `volumes/app/embeddings/` |
| 容器内，代码实际读取的位置 | `/app/internal/core/embeddings/` |

完成上一步的目录权限准备后，在服务器仓库根目录依次执行以下两条命令。命令暂时关闭离线模式以允许下载，不调用付费模型；下载结果通过挂载保留在宿主机，`--rm` 删除临时容器不会删除模型：

```bash
docker compose -f compose.prod.yaml run --rm --no-deps \
  -e HF_HUB_OFFLINE=0 -e TRANSFORMERS_OFFLINE=0 \
  llmops-api hf download Alibaba-NLP/gte-multilingual-base \
  --cache-dir /app/internal/core/embeddings

docker compose -f compose.prod.yaml run --rm --no-deps \
  -e HF_HUB_OFFLINE=0 -e TRANSFORMERS_OFFLINE=0 \
  llmops-api hf download Alibaba-NLP/new-impl \
  --cache-dir /app/internal/core/embeddings
```

下载成功后，服务器目录应包含：

```text
volumes/app/embeddings/
├── models--Alibaba-NLP--gte-multilingual-base/
│   ├── blobs/
│   ├── refs/
│   └── snapshots/
└── models--Alibaba-NLP--new-impl/
    ├── blobs/
    ├── refs/
    └── snapshots/
```

无法联网时，也可以将本地 `llmops-api/internal/core/embeddings/` 的完整内容复制到服务器 `volumes/app/embeddings/`，保留两个仓库的 `snapshots`、`blobs`、`refs` 和符号链接，避免多套一层 `embeddings/`。导入后确保文件对 UID/GID `10001` 可读写。复制到服务器源码中的 `llmops-api/internal/core/embeddings/` 不会填充当前 Compose 挂载的目录。

如果助手聊天出现 `We couldn't connect to 'https://hf-mirror.com'`，同时堆栈包含 `Cannot find the requested files in the disk cache and outgoing traffic has been disabled`，先检查模型缓存是否完整、目录是否正确、文件权限和符号链接是否可读。这个错误表示离线加载找不到所需文件，不能仅凭镜像地址判断网络故障；只有下载命令本身连接失败时，才继续排查服务器网络。

已启动服务后补充模型或修正挂载、环境配置，需要重新创建 API/Celery，让模型路径和配置重新读取：

```bash
docker compose -f compose.prod.yaml up -d --force-recreate llmops-api llmops-celery
```

再验证助手聊天或文档索引；真实业务可能调用付费模型。若浏览器出现 Werkzeug Debugger 页面，检查服务器后端配置是否为 `FLASK_ENV=production`、`FLASK_DEBUG=0`，修改后执行上面的重新创建命令。

Dockerfile 安装了 PDF/OCR/Office 系统工具，但 tiktoken、NLTK 或 Unstructured 仍可能首次下载资源，不能将容器启动成功当成所有文档格式均已验证。

PostgreSQL 空库初始化会执行 `docker/postgres/init.sql`；已有数据库不会重跑初始化脚本。数据库就绪后确认 UUID 扩展，再执行一次迁移：

```bash
docker compose -f compose.prod.yaml exec -T postgres \
  sh -c 'psql -U "$POSTGRES_USER" -d llmops -v ON_ERROR_STOP=1' <<'SQL'
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
SQL

docker compose -f compose.prod.yaml run --rm --no-deps \
  llmops-api flask --app app.http.app:create_app db upgrade
```

迁移失败先解决错误，再启动应用。`MIGRATION_ENABLED` 默认关闭，建议使用一次性命令；设为 `true` 只让 API 启动时迁移，Celery 不迁移。

## 4. 配置域名与 HTTPS 证书

将域名 `llmops.qiuyouyou.cn` 的 A 记录指向服务器 `124.220.175.85`。如果配置了 AAAA 记录，也要确保其指向该服务器可用的 IPv6 地址，否则删除这条不适用的记录。腾讯云安全组与服务器防火墙需允许 TCP 80 和 443，且这两个宿主机端口不能已被其他进程占用。

在服务器仓库根目录的 `nginx/ssl/` 放置：

```text
nginx/ssl/llmops.qiuyouyou.cn_bundle.crt
nginx/ssl/llmops.qiuyouyou.cn.key
```

证书须覆盖 `llmops.qiuyouyou.cn`。`.crt` 为 PEM 格式的完整证书链，域名证书在前、中间证书在后；`.key` 为匹配的、可无交互加载的 PEM 私钥。下载包文件名不同时，可重命名为上述名称，或同步修改 `nginx/conf.d/default.conf` 的两个路径。证书链与权限要求见 [Nginx HTTPS 文档](https://nginx.org/en/docs/http/configuring_https_servers.html)。

```bash
mkdir -p nginx/ssl
# 上传证书与私钥后执行：
chmod 644 nginx/ssl/llmops.qiuyouyou.cn_bundle.crt
chmod 600 nginx/ssl/llmops.qiuyouyou.cn.key
docker compose -f compose.prod.yaml run --rm --no-deps llmops-nginx nginx -t
```

证书目录只读挂载到入口容器 `/etc/nginx/ssl`，无需重建镜像。没有证书文件时 Nginx 无法启动；配置检查通过后再启动入口。Git 和 Docker 构建已忽略证书目录中的文件，仅保留 `README.md` 说明。

若使用 GitHub 登录，将服务器 `llmops-api/.env` 中的 `GITHUB_REDIRECT_URI` 以及 GitHub OAuth App 的回调地址同步设置为 `https://llmops.qiuyouyou.cn/auth/authorize/github`；这是前端回调页面，不加 `/api` 前缀。环境变量变更后需要重新创建 API/Celery 容器。

## 5. 启动和检查应用

```bash
docker compose -f compose.prod.yaml up -d llmops-api llmops-celery llmops-web llmops-nginx
docker compose -f compose.prod.yaml ps
docker compose -f compose.prod.yaml exec llmops-nginx nginx -t
docker compose -f compose.prod.yaml logs --tail=100 llmops-api llmops-celery llmops-nginx
curl -I http://llmops.qiuyouyou.cn/
curl --resolve llmops.qiuyouyou.cn:443:127.0.0.1 -fsS https://llmops.qiuyouyou.cn/
curl --resolve llmops.qiuyouyou.cn:443:127.0.0.1 -sS -i https://llmops.qiuyouyou.cn/api/apps
```

无 Token 的 `/api/apps` 应返回后端鉴权失败 JSON，用于检查代理、HTTP 与鉴权链路；不验证数据库 Schema、模型或业务成功。不要使用会调用模型的 `/api/ping`。Celery 日志应出现 `ready` 和注册的任务。

HTTP 检查应返回 308 和 HTTPS 地址；两个 HTTPS 检查通过本机端口验证证书及代理，不依赖公网 DNS。浏览器访问 `https://llmops.qiuyouyou.cn/`，不要使用 HTTPS IP 地址代替域名。前端 5173 和 API 5001 已不发布，不需要开放。登录、流式聊天、停止任务、文档索引需要随后进行真实业务验证，模型调用可能产生费用。

## 更新和数据保留

修改环境文件后重新创建 API/Celery，单独 `restart` 不会加载新配置：

```bash
docker compose -f compose.prod.yaml up -d --force-recreate llmops-api llmops-celery
```

代码更新后重建镜像；如果有数据库迁移，先备份并停止应用，执行一次迁移，再启动。升级本次入口代理配置时执行：

```bash
docker compose -f compose.prod.yaml build llmops-web
docker compose -f compose.prod.yaml up -d llmops-api llmops-celery llmops-web llmops-nginx
```

只修改入口 Nginx 配置文件时无需构建镜像，检查语法后重新加载：

```bash
docker compose -f compose.prod.yaml exec llmops-nginx nginx -t
docker compose -f compose.prod.yaml exec llmops-nginx nginx -s reload
```

从旧 HTTP 配置升级到本次 HTTPS 配置时，先上传证书并检查，再创建包含 443 端口与证书挂载的入口容器；单独 reload 不能新增 Docker 端口映射或挂载：

```bash
docker compose -f compose.prod.yaml run --rm --no-deps llmops-nginx nginx -t
docker compose -f compose.prod.yaml up -d --no-deps llmops-nginx
```

HTTPS 升级继续使用前端 `/api` 地址，无需再次构建前端。证书续期由服务器单独处理；更新 `nginx/ssl` 中的证书和私钥后执行 `nginx -t` 与 `nginx -s reload`，Nginx 会重新读取该目录中的文件。

`docker compose -f compose.prod.yaml down` 停止容器并保留 `volumes/` 中的绑定目录数据；不要删除这些目录。本地环境文件和已有数据目录属于服务器部署状态，更新代码时保留。
