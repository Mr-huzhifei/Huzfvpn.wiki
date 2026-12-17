# Reverse Proxy

**语言 / Language:** [English](EN-operations-reverse-proxy) · [简体中文](ZH-operations-reverse-proxy) · [Русский](RU-operations-reverse-proxy) · [فارسی](FA-operations-reverse-proxy)


A reverse proxy lets you serve the panel and subscription on a clean domain with
automatic HTTPS, and hide the real ports behind ports 80/443. Prefer to let the
panel terminate TLS directly? Get a certificate with the
[`x-ui` SSL menu](EN-config-ssl-certificates) instead.

## Generate a config

> **ReverseProxyGenerator:** This interactive helper is not available in GitHub Wiki. Use the surrounding setup instructions and examples to configure this feature.

> **Note:**
> The panel uses WebSockets for live updates, so the proxy must pass the
> `Upgrade`/`Connection` headers (the Nginx output above already does). Caddy
> handles WebSocket upgrades automatically.

## Nginx + certificate

With Nginx, obtain a certificate with `certbot` (or `acme.sh`) and reference it
in the server block:

```bash title="certbot"
certbot certonly --nginx -d panel.example.com
```

Reload Nginx after installing the certificate, and set up automatic renewal
(`certbot renew` runs on a timer by default).

## Caddy

Caddy obtains and renews certificates for you — point a Caddyfile at the panel
and it just works:

```text title="Caddyfile"
panel.example.com {
    reverse_proxy 127.0.0.1:2053 {
        header_up X-Real-IP {remote_host}
    }
}
```

## Tips

- Keep the panel's **web base path** even behind a proxy; defense in depth.
- If you terminate TLS at the proxy, you may want `XUI_SKIP_HSTS=true` on the
  panel — see the [environment variables reference](EN-reference-env-vars).
- Proxy the [subscription](EN-config-subscription) server too, so its contents
  are served over HTTPS.

---
[Wiki home](Home) · [Source: Reverse Proxy](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/en/operations/reverse-proxy.mdx)
