# Huzf Documentation

**Huzf** is a self-hosted web panel for configuring and operating proxy services, clients, and multiple servers. It brings common management tasks into one browser-based interface and reduces the need to maintain service configuration by hand.

This site includes setup and operations guides, an API reference, and interactive configuration tools. Config generators run locally in your browser; their inputs are not sent to Huzf servers.

## Get started
- **[Meet Huzf](EN-guide)** — See how the panel, service processes, and client apps fit together.
- **[Installation](EN-guide-installation)** — Deploy with the install script, Docker, or a manual setup.
- **[First login & security](EN-guide-first-login)** — Find your credentials and secure access before exposing services.
- **[Configure REALITY](EN-config-reality)** — Start with a VLESS + REALITY inbound.

## What you can do

- **Configure proxy services** — manage protocols including VLESS, VMess, Trojan, Shadowsocks, WireGuard, AmneziaWG, TUIC, Hysteria2, and MTProto.
- **Manage clients** — set traffic quotas, expiry, IP and device limits, and generate share links, QR codes, and subscriptions.
- **Operate multiple servers** — manage nodes, outbounds, routing, and traffic statistics centrally.
- **Automate operations** — use the REST API, Telegram / Discord bots, and backups.
- **Choose your deployment** — use SQLite or PostgreSQL, and deploy with Docker if preferred.

## Suggested reading order

1. Read [Meet Huzf](EN-guide) to understand how the panel and services work together.
2. Follow the [installation guide](EN-guide-installation).
3. Use [First login](EN-guide-first-login) to verify your credentials and secure the panel.
4. Create an inbound and client, then configure [subscriptions](EN-config-subscription) or [multi-node management](EN-operations-multi-node) as needed.

> **Note:**
> Configuration tools generate output in your browser. Share links and subscription URLs often contain credentials; do not post them in issues, screenshots, or third-party sites.

---
[Wiki home](Home) · [Source: Huzf Documentation](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/en/index.mdx)
