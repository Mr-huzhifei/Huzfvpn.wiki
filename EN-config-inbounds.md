# Inbounds & Protocols

**语言 / Language:** [English](EN-config-inbounds) · [简体中文](ZH-config-inbounds) · [Русский](RU-config-inbounds) · [فارسی](FA-config-inbounds)


An **inbound** is a listener that accepts client connections on a port using a
particular protocol and transport. Most of your day-to-day work is creating and
managing inbounds and the clients inside them.

## Create an inbound

### Add an inbound

Open **Inbounds → Add**, give it a remark, pick a **protocol**, and choose a
**port** and listen address.

### Choose a transport and security

Pick the transport (TCP, WebSocket, gRPC, HTTPUpgrade, XHTTP, …) and the security
layer (none, TLS, or REALITY). See [Transports](EN-config-transports) and
[REALITY](EN-config-reality).

### Add clients

Add one or more clients, each with its own credential, limits, and share link.
See [Clients](EN-config-clients).

### Set traffic limit, expiry, and reset

Optionally cap total traffic and set an expiry date for the inbound, and choose a
periodic **traffic reset** schedule: `never` (default), `hourly`, `daily`,
`weekly`, or `monthly`.

For `monthly` resets, select a day from 1 to 31. If the selected day does not
exist in a shorter month, the reset runs on that month's last day.

Enable **Keep client usage** to reset only the inbound's counters on its schedule.
Clients keep their accumulated usage until their own reset. With the switch off,
the schedule also resets the attached clients' usage, including their usage on
other inbounds. Upgrade the master and the nodes hosting the inbound before
enabling this option on a managed inbound.

## Supported protocols

The inbound editor accepts these protocols:

| Protocol               | Notes                                                                    |
| ---------------------- | ------------------------------------------------------------------------ |
| **VLESS**              | Lightweight; the basis for REALITY + XTLS-Vision. Recommended.           |
| **VMess**              | Older but very widely supported by clients.                              |
| **Trojan**             | TLS-based; supports XTLS and fallbacks.                                   |
| **Shadowsocks**        | Includes Shadowsocks-2022 (`2022-blake3-*`) ciphers.                      |
| **WireGuard**          | Modern tunnel. **Client AllowedIPs** sets the routed ranges written into downloaded client configs and QR codes (blank = full tunnel). |
| **AmneziaWG**          | Obfuscated WireGuard fork, embedded in the panel process. See [AmneziaWG](EN-config-amneziawg). |
| **Hysteria2**          | Selected as `hysteria`; the panel emits `hysteria2://` links.             |
| **HTTP**               | HTTP proxy.                                                             |
| **Mixed (SOCKS/HTTP)** | A combined SOCKS + HTTP listener.                                        |
| **Dokodemo-door / Tunnel** | Port forwarding / traffic redirect.                                 |
| **MTProto**            | Telegram MTProto proxy, served by a bundled `mtg` process (not Xray).    |
| **TUIC**               | QUIC-based proxy protocol (v5), served by an in-process native Go server. See [TUIC](EN-config-tuic). |
| **MASQUE**             | CONNECT-IP tunnel over HTTP/3 or HTTP/2, always behind TLS; delivered to clients as a `masque://` share link or through the JSON subscription. See [MASQUE](EN-config-masque). |

> **Note:**
> Hysteria2 isn't a separate protocol internally — it's the `hysteria` protocol
> with the transport version set to 2, and the panel generates `hysteria2://`
> share links for it.

## Fallbacks — multiple protocols on one port

Fallbacks let a single TLS port (e.g. `443`) serve more than one protocol — for
example VLESS **and** Trojan — by routing unmatched handshakes to a child
inbound. In 3x-ui, fallbacks are managed in the panel (a master inbound's
**Fallbacks** list) rather than hand-written into JSON.

Fallbacks are available only when the master inbound is:

- **VLESS** or **Trojan**,
- on the raw **TCP** transport,
- with **TLS** or **REALITY** security.

Each fallback rule targets a child inbound and can match on `path`, `alpn`, and
`dest`. Client share links for a fallback child are automatically rewritten to
advertise the master's address, port, and TLS.

## Not sure which to pick?

Use the wizard to get a recommendation based on your goals and clients:

> **ProtocolWizard:** This interactive helper is not available in GitHub Wiki. Use the surrounding setup instructions and examples to configure this feature.

> **Note:**
> For censorship resistance with modern clients, **VLESS + REALITY +
> XTLS-Vision** is the usual best choice — continue to
> [REALITY](EN-config-reality).

---
[Wiki home](Home) · [Source: Inbounds & Protocols](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/en/config/inbounds.mdx)
