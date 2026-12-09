# Huzf 文档

**Huzf** 是一个面向自托管环境的 Web 管理面板，用于配置和运维代理服务、客户端与多台服务器。它把日常操作集中在浏览器中，减少手动维护配置文件的工作。

本站包含安装与运维指南、API 参考，以及可在浏览器中使用的配置工具。配置生成器在本地页面运行，输入内容不会提交到 Huzf 服务器。

## 开始使用
- **[认识 Huzf](ZH-guide)** — 了解面板、服务进程与客户端之间如何协作。
- **[安装](ZH-guide-installation)** — 使用安装脚本、Docker 或手动方式部署。
- **[首次登录与安全](ZH-guide-first-login)** — 找到登录凭据，并在开放服务前完成基础加固。
- **[配置 REALITY](ZH-config-reality)** — 从 VLESS + REALITY 入站开始配置。

## 能做什么

- **配置代理服务**：管理 VLESS、VMess、Trojan、Shadowsocks、WireGuard、AmneziaWG、TUIC、Hysteria2、MTProto 等协议。
- **管理客户端**：设置流量额度、到期时间、IP 与设备限制，并生成分享链接、二维码和订阅。
- **运维多台服务器**：集中管理节点、出站、路由和流量统计。
- **自动化集成**：使用 REST API、Telegram / Discord 机器人和备份功能。
- **按需部署**：使用 SQLite 或 PostgreSQL，并可通过 Docker 运行。

## 推荐阅读顺序

1. 阅读[认识 Huzf](ZH-guide)，了解面板与代理服务的关系。
2. 按[安装指南](ZH-guide-installation)部署。
3. 按[首次登录指南](ZH-guide-first-login)确认凭据并加固访问。
4. 创建入站、添加客户端，再按需配置[订阅](ZH-config-subscription)或[多节点](ZH-operations-multi-node)。

> **Note:**
> 配置工具在浏览器中本地生成内容。分享链接和订阅地址通常包含敏感凭据；请勿公开粘贴到 issue、截图或第三方网站。

---
[Wiki home](Home) · [Source: Huzf 文档](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/zh/index.mdx)
