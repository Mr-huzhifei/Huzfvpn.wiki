# Ports & Firewall

**语言 / Language:** [English](EN-reference-ports-firewall) · [简体中文](ZH-reference-ports-firewall) · [Русский](RU-reference-ports-firewall) · [فارسی](FA-reference-ports-firewall)


Open only the ports you actually use. Below are the common ones and a generator
for `ufw` and `nftables` rules.

## Common ports

| Port (default) | Purpose                                   |
| -------------- | ----------------------------------------- |
| `22`           | SSH (keep this open!).                     |
| `2053`         | Panel (configurable).                     |
| `2096`         | Subscription server (if separate).        |
| `443`          | A common inbound port (TLS / REALITY).    |
| `80` / `443`   | Reverse proxy (if you run one).           |

Your actual inbound ports depend on the inbounds you create.

## Generate firewall rules

> **FirewallRulesGenerator:** This interactive helper is not available in GitHub Wiki. Use the surrounding setup instructions and examples to configure this feature.

> **Warning:**
> Always keep SSH allowed before enabling a default-deny policy, and test from a
> second session so you don't lock yourself out.

## Related
- **[Security](EN-operations-security)** — Fail2ban, IP limits, and hardening.
- **[Environment variables](EN-reference-env-vars)** — XUI_PORT and friends.

---
[Wiki home](Home) · [Source: Ports & Firewall](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/en/reference/ports-firewall.mdx)
