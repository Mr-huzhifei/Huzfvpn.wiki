# 常见问题

**语言 / Language:** [简体中文](ZH-help-faq) · [English](EN-help-faq) · [Русский](RU-help-faq) · [فارسی](FA-help-faq)


## Huzf 是免费且开源的吗？

是的。Huzf 以 GPL-3.0 许可证发布。源码、版本和开发进度都可以在
[Huzf GitHub 仓库](https://github.com/Mr-huzhifei/Huzfvpn)查看。

## 它能运行在哪些系统上？

绝大多数主流 Linux 发行版（Ubuntu、Debian、CentOS/RHEL 及其衍生版、
Fedora、Arch、Alpine 等），并支持 `amd64`、`arm64` 以及其他架构。
它同样可以作为 Docker 容器运行。参见[安装](ZH-guide-installation)。

## 选 SQLite 还是 PostgreSQL？

SQLite 是默认选项，适用于大多数部署场景。对于规模更大的部署，可以通过
`HUZF_DB_TYPE=postgres` 和 `HUZF_DB_DSN` 启用 PostgreSQL —— 参见
[环境变量](ZH-reference-env-vars)。

## 哪些客户端应用可以配合使用？

任何兼容 Xray 的客户端 —— 例如 v2rayNG、Hiddify 以及 Clash/Mihomo。
导入客户端的分享链接或 QR 码，或者使用
[订阅](ZH-config-subscription)。

## 我该如何更新？

重新运行安装脚本（它会原地更新），或者拉取新的 Docker 镜像。
参见[安装](ZH-guide-installation)以及
[发布页面](https://github.com/Mr-huzhifei/Huzfvpn/releases)。

## 我可以在哪里获取帮助？

遇到问题时，先查看[故障排查](ZH-help-troubleshooting)。如需进一步协助，请在
[Huzf GitHub Issues](https://github.com/Mr-huzhifei/Huzfvpn/issues)
提交问题，并附上 Huzf 版本、系统环境、相关日志和可复现步骤。提交前请删除密码、令牌、私钥和完整订阅链接等敏感信息。

---
[Wiki home](Home) · [Source: 常见问题](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/zh/help/faq.mdx)
