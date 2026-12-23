# Docker Images Pusher

用 GitHub Actions 把境外仓库（Docker Hub、ghcr.io、gcr.io、quay.io、docker.elastic.co 等）的镜像转存到阿里云 ACR，供内网服务器拉取。

基于 [tech-shrimp/docker_image_pusher](https://github.com/tech-shrimp/docker_image_pusher)（Apache-2.0）修改：改为 skopeo 流式转存、按镜像分片并行、去掉不必要的磁盘清理。

## 工作方式

`.github/workflows/docker.yaml` 在 **push 到 main** 或 **手动触发** 时执行：

1. 6 个 shard（matrix）各占一台 runner，并行处理 `images.txt`。镜像按有效行序号取模分配，127 个镜像约 21–22 个/shard。
2. 每个 shard 先全量扫描清单做重名检测，再只复制属于自己分片的镜像。
3. 用 `quay.io/skopeo/stable` 容器做 `skopeo copy docker://源 docker://阿里云目标`，逐层流式转发，不在本地落地整镜像。
4. 单个镜像失败自动重试 3 次（间隔 30s，已推送的 blob 会跳过），仍失败则记入失败清单，全部处理完后该 shard `exit 1`；其它 shard 不受影响（`fail-fast: false`）。
5. 同一分支同时只允许一个 workflow 实例运行（concurrency），避免两次运行并发覆盖同名 tag。

实测：127 个镜像、全部已存在时的增量转存约 **2.5 分钟**（6 shard 并行）；改并行前的串行版本约 15 分钟。

## 一次性配置

1. 阿里云容器镜像服务 <https://cr.console.aliyun.com/> 启用个人实例，创建一个命名空间。
2. 在仓库 Settings → Secrets and variables → Actions 添加 4 个 secret：

   | Secret | 含义 |
   | --- | --- |
   | `ALIYUN_REGISTRY` | 仓库地址，如 `registry.cn-hangzhou.aliyuncs.com` |
   | `ALIYUN_NAME_SPACE` | 命名空间名 |
   | `ALIYUN_REGISTRY_USER` | 访问凭证用户名 |
   | `ALIYUN_REGISTRY_PASSWORD` | 访问凭证密码 |

3. 仓库 Actions 已启用即可（本仓库已配好）。

## 添加镜像

编辑 `images.txt`，每行一个镜像，提交后自动触发转存。

```text
# 注释和空行会被忽略
redis:latest
docker.elastic.co/elasticsearch/elasticsearch:9.6.0
ghcr.io/goauthentik/server:2026.8.7
xiaoyaliu/alist                      # 不带 tag 默认 latest
nvidia/cuda:13.5.1-tensorrt-runtime-ubuntu26.04 --platform=linux/arm64
```

规则：

- 任意仓库的完整引用都可以，末尾不带 tag 视为 `latest`。
- `--platform=linux/arm64` 指定架构，**默认只复制 amd64**。它只是选架构并给输出名加前缀，不做真正的多架构 manifest list 合并。
- 以 `#` 开头的行是注释。

## 输出命名规则

目标名只保留源引用的最后一段（镜像名:tag），并按需加前缀：

| 源 | 目标 |
| --- | --- |
| `docker.elastic.co/elasticsearch/elasticsearch:9.6.0` | `<仓库>/<命名空间>/elasticsearch:9.6.0` |
| `ghcr.io/goauthentik/server:2026.8.7` | `.../server:2026.8.7` |
| `ubuntu/rabbitmq:4.0-26.04_stable` | `.../ubuntu_rabbitmq:4.0-26.04_stable`（与 `rabbitmq` 重名，加命名空间前缀） |
| `rabbitmq:management` | `.../rabbitmq:management`（重名但无命名空间，不加前缀） |
| `nvidia/cuda:...-tensorrt-runtime-...` 带 `--platform=linux/arm64` | `.../linux_arm64_cuda:...` |

重名判断基于镜像名（不含 tag），跨不同命名空间时才会加前缀；同一命名空间下的多个 tag 不受影响。

## 拉取使用

```bash
docker login registry.cn-hangzhou.aliyuncs.com
docker pull registry.cn-hangzhou.aliyuncs.com/<命名空间>/<镜像名>:<tag>
```

把 ACR 仓库设为「公开」后，内网服务器可免登录直接 pull。

## 已知行为与限制

- **tag 会漂移**：`latest`、`lts`、`lts-jdk17` 等别名随上游变化，转存后本地版本也跟着变。需要可复现的部署，请在目标环境按 digest 固定镜像。
- **压缩格式**：复制时统一重压为 gzip 并把清单转成 Docker v2s2，兼容旧版 docker 客户端；代价是冷转存大镜像要重新压缩，比保留上游压缩慢。
- **签名**：`--remove-signatures`，不保留源镜像签名。
- **没有定时任务**：只有提交 `images.txt` 或手动触发才会转存；需要定期同步 `latest` 类 tag 时，自行在 workflow 里加 `schedule`。
- **失败通知**：失败只体现在 Actions 红色结论上，没有额外通知，需自行查看。
- **分片数**：`shard: [0..5]`。ACR 个人版对并发推送有限流，加 shard 时一次加 1–2 个并观察失败率；当前实测 6 路并发无问题。
- **不计磁盘清理**：skopeo 流式转发不占本地磁盘，故去掉了 `free-disk-space`，每轮省 2.5–3.5 分钟。若后续出现 `No space left`，恢复该步骤即可（workflow 内有注释）。
- **Actions 配额**：仓库为 public 时免费；转私有后按 job 数（6 倍）计分钟。

## 排障

- 看某个 shard 的日志：Actions → 对应 run → `Pull (shard N/6)` → `Copy and push image to Aliyun`。失败清单在日志末尾。
- `Unexpectedly received a manifest list...`：skopeo 版本过旧，必须用 `quay.io/skopeo/stable` 容器，不要换成 apt 版。
- `connection reset` / `TLS handshake timeout`：阿里云认证端点的网络抖动，workflow 已自动重试 3 次；持续失败再重跑一次 run。
- `No space left on device`：恢复 `free-disk-space` 步骤。
- 某镜像在 ACR 上 tag 被覆盖：同一次运行时两个 shard 不会处理同一行，检查是否有其它流程在推送同名 tag。

## 镜像清单

`images.txt` 当前 127 个镜像，按主题分组：数据库（MySQL/MariaDB/PostgreSQL/Redis/ClickHouse/Milvus/Elasticsearch/Kibana/Logstash/MongoDB）、中间件（Kafka/RabbitMQ/Nacos/EMQX/Mosquitto）、可观测性（Prometheus/Alertmanager/Grafana/Loki/Alloy/cAdvisor/HertzBeat）、身份与文档处理（authentik、unstructured、docling、Gotenberg）、Java（BellSoft Liberica JDK/JRE、Arthas）、AI 运行时（CUDA、ROS）、语言工具链（Go/Python/Node/Rust）及系统基础镜像。
