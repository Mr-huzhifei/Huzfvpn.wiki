<p align="center"><img src="https://raw.githubusercontent.com/wiki/Mr-huzhifei/Huzfvpn/assets/wiki-hero.svg" alt="Huzf — 自托管网络控制面板" width="100%"></p>

<p align="center"><strong>自托管基础设施，一个清晰的控制入口。</strong><br>从部署、配置到运维，快速找到 Huzf 所需文档。</p>

<p align="center"><a href="ZH-guide-installation">开始安装</a>　·　<a href="ZH-guide">认识 Huzf</a>　·　<a href="https://github.com/Mr-huzhifei/Huzfvpn">源码与版本</a></p>

---

## 快速开始

| 01 · 部署 | 02 · 加固 | 03 · 接入 |
|:--|:--|:--|
| 按[安装指南](ZH-guide-installation)选择安装脚本、Docker 或手动部署。 | 首次登录后，按[安全指南](ZH-guide-first-login)检查凭据和访问设置。 | 创建[入站](ZH-config-inbounds)与客户端，再按需配置[订阅](ZH-config-subscription)。 |

## Huzf 能做什么

| 🌐 服务配置 | 👥 客户端管理 |
|:--|:--|
| 管理 VLESS、VMess、Trojan、Shadowsocks、WireGuard、AmneziaWG、TUIC、Hysteria2、MTProto 等协议。 | 设置流量额度、到期时间、IP 与设备限制；生成分享链接、二维码和订阅。 |
| 🛰️ 多节点运维 | ⚙️ 自动化与部署 |
| 集中管理节点、出站、路由和流量统计。 | 使用 REST API、Telegram / Discord 机器人和备份；按需选择 SQLite、PostgreSQL 或 Docker。 |

## 工作方式

```mermaid
flowchart LR
    Admin[管理员 / 浏览器] --> Panel[Huzf 管理面板]
    Panel --> Services[代理服务与入站]
    Panel --> Nodes[远程节点]
    Client[客户端应用] --> Services
    Integrations[REST API / 机器人] <--> Panel
```

## 文档导航

| 入门与部署 | 配置与连接 | 运维与排障 | 参考资料 |
|:--|:--|:--|:--|
| [认识 Huzf](ZH-guide)<br>[安装](ZH-guide-installation)<br>[更新与卸载](ZH-guide-update-uninstall) | [入站](ZH-config-inbounds)<br>[客户端](ZH-config-clients)<br>[分享链接](ZH-config-share-links)<br>[REALITY](ZH-config-reality) | [多节点](ZH-operations-multi-node)<br>[备份与恢复](ZH-operations-backup-restore)<br>[安全](ZH-operations-security)<br>[故障排查](ZH-help-troubleshooting) | [环境变量](ZH-reference-env-vars)<br>[端口与防火墙](ZH-reference-ports-firewall)<br>[常见问题](ZH-help-faq)<br>[API 参考](EN-API-Overview) |

> **安全提醒**：配置工具在浏览器本地生成内容。分享链接和订阅地址可能包含凭据，不要公开粘贴到 issue、截图或第三方网站。

---

<p align="center"><a href="Home">语言选择</a>　·　<a href="EN-Home">English</a>　·　<a href="FA-Home">فارسی</a>　·　<a href="RU-Home">Русский</a>　·　<a href="https://github.com/Mr-huzhifei/Huzfvpn">GitHub 仓库</a></p>
