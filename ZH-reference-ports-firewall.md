# 端口与防火墙

**语言 / Language:** [简体中文](ZH-reference-ports-firewall) · [English](EN-reference-ports-firewall) · [Русский](RU-reference-ports-firewall) · [فارسی](FA-reference-ports-firewall)


只开放你实际会用到的端口。下面列出了常用端口，并提供了一个用于生成
`ufw` 和 `nftables` 规则的生成器。

## 常用端口

| Port (default) | Purpose                                   |
| -------------- | ----------------------------------------- |
| `22`           | SSH（务必保持开放！）。                    |
| `2053`         | 面板（可配置）。                          |
| `2096`         | 订阅服务器（如果单独部署）。              |
| `443`          | 常用的入站端口（TLS / REALITY）。         |
| `80` / `443`   | 反向代理（如果你运行了反向代理）。        |

实际的入站端口取决于你创建的入站配置。

## 生成防火墙规则

> **FirewallRulesGenerator:** This interactive helper is not available in GitHub Wiki. Use the surrounding setup instructions and examples to configure this feature.

> **Warning:**
> 在启用默认拒绝策略之前，请始终保持 SSH 处于允许状态，并在另一个会话中进行测试，以免把自己锁在外面。

## 相关内容
- **[安全](ZH-operations-security)** — Fail2ban、IP 限制与安全加固。
- **[环境变量](ZH-reference-env-vars)** — HUZF_PORT 及相关变量（兼容旧 XUI_* 名称）。

---
[Wiki home](Home) · [Source: 端口与防火墙](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/zh/reference/ports-firewall.mdx)
