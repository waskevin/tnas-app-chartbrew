# Chartbrew for TerraMaster TOS

Chartbrew  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Chartbrew 是一个自托管报表平台，可连接 API、SQL/NoSQL 数据源，创建图表和可编辑仪表盘，并支持查询编辑、定时任务和嵌入式视图。官方部署需要 PostgreSQL 或 MySQL 与 Redis，不能只运行单个前端容器。

- 上游项目：https://chartbrew.com
- Docker 镜像：razvanilin/chartbrew:6.0.1（官方 README 使用的 Docker Hub 镜像；该标签提供 linux/amd64 与 linux/arm64）
- 项目仓库：https://github.com/waskevin/tnas-app-chartbrew

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 6.0.1，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

Compose 已按官方 PostgreSQL 示例拆分为 `chartbrew`、`db` 和 `redis` 三个服务，Web 端口为宿主 `10063`，API 端口为宿主 `10064`；`/data/postgres` 和 `/data/redis` 用于持久化。首次部署应将 `CB_ENCRYPTION_KEY`、数据库密码、Redis 密码和队列密码替换为管理员生成的值，并把 `CB_PUBLIC_HOST`/`CB_PUBLIC_API_HOST` 改为 NAS 地址。

如应用提供 Web UI，请根据上游文档和镜像暴露端口配置 TOS 应用端口映射；不要直接复用系统保留端口。数据目录应映射到 NAS 应用数据目录，以便升级和备份。

## 配置与数据

- 配置项以官方 Docker 文档为准：`CB_ENCRYPTION_KEY` 使用 32 字节 AES 密钥；`CB_API_HOST/PORT`、数据库和 Redis 连接变量必须与 Compose 服务名一致。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Chartbrew 上游项目许可证为准。

## 相关链接

- 上游：https://chartbrew.com
- 镜像：https://hub.docker.com/r/razvanilin/chartbrew
- 官方 Compose：https://github.com/chartbrew/chartbrew/blob/master/docker-compose-postgres.yml


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
