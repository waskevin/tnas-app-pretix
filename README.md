# Pretix for TerraMaster TOS

Pretix  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Pretix 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://pretix.eu/
- Docker 镜像：highcanfly/pretix:hcf-oci-test

容器端口 80 映射为 TOS 端口 10103。Pretix 官方运行需要 PostgreSQL 和 Redis，Compose 同时提供这两个依赖并通过健康检查后再启动 Web 服务；`/data`、`/etc/pretix`、PostgreSQL 和 Redis 数据均使用持久化命名卷。
- 项目仓库：https://github.com/waskevin/tnas-app-pretix

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 hcf-oci-test，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

如应用提供 Web UI，请根据上游文档和镜像暴露端口配置 TOS 应用端口映射；不要直接复用系统保留端口。数据目录应映射到 NAS 应用数据目录，以便升级和备份。

## 配置与数据

- 配置项以官方镜像文档为准。
- `pretix.cfg` 仅包含容器间内部数据库连接配置，不包含用户登录凭证、令牌或私钥；部署后应按本地安全策略更换内部数据库密码。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Pretix 上游项目许可证为准。

## 相关链接

- 上游：https://pretix.eu/
- 镜像：https://hub.docker.com/r/highcanfly/pretix

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：包含 Pretix、PostgreSQL、Redis 的完整启动配置。
- pretix.cfg：与依赖服务名称一致的 Pretix 配置。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
