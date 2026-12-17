# Share Links

**语言 / Language:** [English](EN-config-share-links) · [简体中文](ZH-config-share-links) · [Русский](RU-config-share-links) · [فارسی](FA-config-share-links)


3x-ui generates a **share link** (and QR code) for each client. Client apps such
as v2rayNG, Hiddify, and Mihomo import these links to configure themselves.

## Link formats

| Scheme         | Shape                                                           |
| -------------- | --------------------------------------------------------------- |
| `vless://`     | `vless://<uuid>@<host>:<port>?<params>#<remark>`                |
| `vmess://`     | `vmess://<base64-json>` (a base64-encoded JSON object)          |
| `trojan://`    | `trojan://<password>@<host>:<port>?<params>#<remark>`           |
| `ss://`        | `ss://<userinfo>@<host>:<port>?<params>#<remark>` (SIP002; Shadowsocks-2022 uses percent-encoded userinfo) |
| `hysteria2://` | `hysteria2://<auth>@<host>:<port>?<params>#<remark>`            |
| `tg://proxy`   | `tg://proxy?server=…&port=…&secret=…` (MTProto)                 |
| `tuic://`      | `tuic://<uuid>:<password>@<host>:<port>?<params>#<remark>` (TUIC v5) |
| `masque://`    | `masque://<host>:<port>?<params>#<remark>` (v2rayNG form; the client login rides the `headers` param) |

The query parameters carry the transport and security settings — `security`,
`sni`, `fp`, `pbk`, `sid`, `spx`, `flow`, `type`, `path`, `host`, `alpn`, and
more.

## Inspect a link

Paste any share link to decode every field. Parsing happens **entirely in your
browser** — the link is never sent over the network.

> **ShareLinkInspector:** This interactive helper is not available in GitHub Wiki. Use the surrounding setup instructions and examples to configure this feature.

> **Warning:**
> Share links contain everything needed to connect as a client, including the
> client's credential. Treat them like passwords.

## Remark template variables

The text after `#` in each link (the **remark**) is generated from a template
you control in Panel Settings (`remarkTemplate`). The default is:

```text
{`INBOUND`}-{`EMAIL`}|📊{{TRAFFIC_LEFT}}|⏳{{DAYS_LEFT}}D
```

Tokens use `{{UPPER_CASE}}` syntax. The template is split on `|` into segments;
a segment whose only value is the unlimited marker `∞` (for `TRAFFIC_LEFT`,
`TRAFFIC_TOTAL`, `DAYS_LEFT`, or `TIME_LEFT`) is dropped, so unlimited clients
don't show empty decorations.

### Available tokens

| Token | Value |
| ----- | ----- |
| `{`EMAIL`}` / `{`USERNAME`}` | Client email (identifier) |
| `{`INBOUND`}` | Inbound remark |
| `{`HOST`}` | Host-row remark (managed hosts) |
| `{`ID`}` / `{{SHORT_ID}}` | Client UUID / its first 8 chars |
| `{{TELEGRAM_ID}}` · `{{SUB_ID}}` · `{`COMMENT`}` | Telegram ID, subscription ID, comment |
| `{`STATUS`}` / `{{STATUS_EMOJI}}` | `active`/`expired`/`depleted`/`disabled` (or ✅⏳🚫) |
| `{{DAYS_LEFT}}` / `{{TIME_LEFT}}` | Days, or `Xd Xh Xm`, remaining (`∞` if unlimited) |
| `{{EXPIRE_DATE}}` / `{{JALALI_EXPIRE_DATE}}` / `{{EXPIRE_UNIX}}` | Expiry as Gregorian / Jalali date / Unix seconds |
| `{{CREATED_UNIX}}` | Creation time (Unix seconds) |
| `{{TRAFFIC_USED}}` / `{{TRAFFIC_LEFT}}` / `{{TRAFFIC_TOTAL}}` | Human-readable usage (`∞` if unlimited) |
| `{{TRAFFIC_USED_BYTES}}` / `{{TRAFFIC_LEFT_BYTES}}` / `{{TRAFFIC_TOTAL_BYTES}}` | Same, in bytes |
| `{`UP`}` / `{`DOWN`}` | Upload / download (human-readable) |
| `{{RESET_DAYS}}` · `{{USAGE_PERCENTAGE}}` | Reset period (days) · used percent |
| `{`PROTOCOL`}` / `{`TRANSPORT`}` / `{`SECURITY`}` | e.g. `VLESS` / `ws` / `REALITY` |

> **Note:**
> Usage tokens (traffic, days, status) appear in the subscription **body** but
> are stripped from the display/QR view, so a shared QR doesn't leak a client's
> remaining quota. Date tokens follow the `datepicker` setting (Gregorian or
> Jalali).

## Related
- **[REALITY](EN-config-reality)** — Generate a VLESS + REALITY config and link.
- **[Subscription](EN-config-subscription)** — Serve all of a client's links from one URL.

---
[Wiki home](Home) · [Source: Share Links](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/en/config/share-links.mdx)
