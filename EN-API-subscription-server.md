# Subscription Server API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `GET /{subPath}{subid}`

Return base64-encoded subscription links for all enabled clients matching the subscription ID. When the request has an Accept: text/html header or ?html=1, renders a styled info page instead. With ?format=info, returns the page view-model as JSON (traffic, expiry, online status; no links) for live polling. The path prefix is configured by subPath.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `subid` | path | Yes | Client subscription ID. |
| `format` | query | No | Set to "info" to get the subscription status view-model as JSON instead of the links. |
| `subPath` | path | Yes |  |

### Responses

- **200** — Successful response

## `GET /{subPath}{subid}/hwid-status`

Return aggregate HWID device-slot usage for the subscription: whether an HWID limit is active, the limit, how many devices are registered and how many slots remain. Read-only — it never registers a device, so asking does not consume a slot. Counters only: no HWID value, email or device metadata. The path prefix is configured by subPath.

Responds with the bare HwidSlotStatus object, not the <code>{success,msg,obj}</code> panel envelope, like the other subscription-server routes. With no HWID limit configured, <code>active</code> is false and every counter is 0.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `subid` | path | Yes | Client subscription ID. |
| `subPath` | path | Yes |  |

### Responses

- **200** — Device-slot counters for the subscription.
- **404** — No enabled client matches the subscription ID. Empty body.
- **500** — Database lookup failed. Empty body.

## `GET /{jsonPath}{subid}`

Return subscription as a JSON array of proxy configs (one per enabled client). Only when JSON subscription is enabled in settings. The path prefix is configured by subJsonPath.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `subid` | path | Yes | Client subscription ID. |
| `jsonPath` | path | Yes |  |

### Responses

- **200** — Successful response

## `GET /{clashPath}{subid}`

Return subscription as a Clash/Mihomo-compatible YAML config, including configured global Clash routing rules. Only when Clash subscription is enabled in settings. The path prefix is configured by subClashPath.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `subid` | path | Yes | Client subscription ID. |
| `clashPath` | path | Yes |  |

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
