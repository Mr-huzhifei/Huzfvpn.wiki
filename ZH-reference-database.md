# 数据库

**语言 / Language:** [简体中文](ZH-reference-database) · [English](EN-reference-database) · [Русский](RU-reference-database) · [فارسی](FA-reference-database)


Huzf 将所有内容——入站、客户端、设置——都存储在数据库中。你在安装时
选择后端；两者都是一等支持。

## SQLite（默认）

位于 `/etc/huzf/huzf.db` 的单个文件。无需任何配置，适合中小型
部署。该文件夹可通过
[`HUZF_DB_FOLDER`](ZH-reference-env-vars#database) 配置（在 Windows 上默认
紧挨着二进制文件存放）。

## PostgreSQL

推荐用于客户端数量庞大或多节点的部署。安装程序既可以为你在本地
安装 PostgreSQL，也可以接受指向现有服务器的 DSN。运行时通过环境变量
选择后端，安装程序会将这些变量写入 `/etc/default/huzf`：

```bash title="/etc/default/huzf"
HUZF_DB_TYPE=postgres
HUZF_DB_DSN=postgres://xui:password@127.0.0.1:5432/xui?sslmode=disable
```

使用 `HUZF_DB_MAX_OPEN_CONNS` 和 `HUZF_DB_MAX_IDLE_CONNS` 调优连接池。

### Docker

`docker compose up -d` 仍然使用 SQLite。若要配合内置的 PostgreSQL
服务运行，请取消 `docker-compose.yml` 中两行 `HUZF_DB_*` 的注释，并使用
对应的 profile 启动：

```bash
docker compose --profile postgres up -d
```

## 从 SQLite 迁移到 PostgreSQL

使用内置命令将现有的 SQLite 安装迁移到 PostgreSQL：

```bash
huzf migrate-db --dsn "postgres://xui:password@127.0.0.1:5432/xui?sslmode=disable"
```

然后在 `/etc/default/huzf` 中设置 `HUZF_DB_TYPE` 和 `HUZF_DB_DSN` 并重启：

```bash
systemctl restart huzf
```

> **Note:**
> 源 SQLite 文件不会被改动——只有在你确认新后端正常工作后，才手动
> 将其删除。

## 备份

无论使用哪种后端，都要定期备份——参见
[备份与恢复](ZH-operations-backup-restore)。

---
[Wiki home](Home) · [Source: 数据库](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/zh/reference/database.mdx)
