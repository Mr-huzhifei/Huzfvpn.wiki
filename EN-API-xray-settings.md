# Xray Settings API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `POST /panel/api/xray/`

Return the Xray config template (JSON string), available inbound tags, client reverse tags, and the configured outbound test URL in one response.

### Responses

- **200** — Successful response

## `GET /panel/api/xray/getDefaultJsonConfig`

Return the built-in default Xray config shipped with the panel (identical to /panel/api/setting/getDefaultJsonConfig).

### Responses

- **200** — Successful response

## `GET /panel/api/xray/getOutboundsTraffic`

Return traffic statistics for every outbound. Each outbound shows up/down/total counters.

### Responses

- **200** — Successful response

## `GET /panel/api/xray/getXrayResult`

Return the most recent Xray process stdout/stderr output. Useful to check for startup errors or runtime warnings.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/update`

Save the Xray JSON config template and optionally the outbound test URL. Both are sent as form fields.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `xraySetting` (string) — Full Xray JSON config template.
- `outboundTestUrl` (string) — URL used for outbound reachability tests. Defaults to https://www.google.com/generate_204.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/warp/{action}`

Manage Cloudflare Warp integration. The action parameter selects the operation.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `action` | path | Yes | data — return Warp stats. del — delete Warp data. config — return current config. reg — register (sends keys). regMasque — register a separate device enrolled for MASQUE and return its warp key pair, addresses and endpoint. changeIp — rotate the endpoint. license — set a Warp+ key. interval — set automatic rotation in hours. |

### Request body

Content-Type: `application/x-www-form-urlencoded`

- `privateKey` (string) — Required when action=reg.
- `publicKey` (string) — Required when action=reg.
- `license` (string) — Required when action=license.
- `interval` (integer) — Non-negative hours between automatic rotations. Required when action=interval; 0 disables rotation.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/nord/{action}`

Manage NordVPN integration. The action parameter selects the operation.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `action` | path | Yes | countries — list available countries. servers — list servers in a country (sends countryId). reg — get NordVPN credentials (sends token). setKey — store NordVPN API key (sends key). data — return current NordVPN connection data. del — delete NordVPN data. |

### Request body

Content-Type: `application/x-www-form-urlencoded`

- `countryId` (string) — Required when action=servers.
- `token` (string) — Required when action=reg.
- `key` (string) — Required when action=setKey.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/pia/{action}`

Manage PIA WireGuard integration. The action parameter selects the operation.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `action` | path | Yes | countries — list available countries from the signed PIA server list. servers — list regions and WireGuard servers in a country (sends countryCode). reg — sign in with a PIA username and password (sends username, password). data — return the signed-in account hint. del — delete stored PIA credentials. addKey — register a WireGuard key with the selected server (sends hostname) and return fields to build the outbound. |

### Request body

Content-Type: `application/x-www-form-urlencoded`

- `username` (string) — Required when action=reg.
- `password` (string) — Required when action=reg.
- `countryCode` (string) — Required when action=servers.
- `hostname` (string) — Required when action=addKey.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/resetOutboundsTraffic`

Reset traffic counters for a specific outbound by tag.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `tag` (string) — Outbound tag to reset (e.g. "proxy", "direct").

### Responses

- **200** — Successful response

## `POST /panel/api/xray/testOutbound`

Test an outbound configuration. Sends the outbound JSON (required), optionally all outbounds (to resolve sockopt.dialerProxy dependencies), and a mode flag.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `outbound` (string) — JSON-encoded single outbound to test (required).
- `allOutbounds` (string) — JSON array of all outbounds — used to resolve dialerProxy chains.
- `mode` (string) — "tcp" for a fast dial-only probe (parallel-safe), "real" for a real-delay probe whose delay is the full request time including tunnel establishment. Default/empty uses a full HTTP probe reporting the warm per-request round-trip. Both HTTP variants run through a temp xray instance.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/testOutbounds`

Test a batch of outbounds (max 50) through one shared temp xray instance. Returns an array of results in input order, each with the outbound tag, delay, HTTP status and a connect/TLS/TTFB timing breakdown.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `outbounds` (string) — JSON array of outbound configs to test (required).
- `allOutbounds` (string) — JSON array of all outbounds — used to resolve dialerProxy chains.
- `mode` (string) — "tcp" for fast dial-only probes (UDP-transport outbounds are still probed over HTTP), "real" for real-delay probes whose delay is the full request time including tunnel establishment. Default/empty routes an HTTP request through each outbound and reports the warm per-request round-trip.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/balancerStatus`

Live state of routing balancers in the running core (RoutingService.GetBalancerInfo): current override and the targets the strategy prefers. Returns a map keyed by balancer tag.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `tags` (string) — Comma-separated balancer tags to query (e.g. "b1,b2").

### Responses

- **200** — Successful response

## `POST /panel/api/xray/balancerOverride`

Force a balancer in the running core to always pick one outbound (RoutingService.OverrideBalancerTarget). Applied live without a restart and kept across config saves; cleared when Xray restarts or the target outbound is removed.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `tag` (string) — Balancer tag (required).
- `target` (string) — Outbound tag to force; it must exist in the running config. Empty clears the override and returns control to the strategy.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/routeTest`

Ask the running core which outbound its router would pick for a synthetic connection (RoutingService.TestRoute). No traffic is sent.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`



### Responses

- **200** — Successful response

## `GET /panel/api/xray/geodata/files`

List the geo databases (.dat files) in the Xray asset folder, with the layout detected from their contents, size, modification time and category count. A database that fails to parse is still listed, with the reason in "error".

### Responses

- **200** — Successful response

## `GET /panel/api/xray/geodata/categories`

One page of a database's categories, each with its entry count and the attributes its domains carry (e.g. "ads", "cn").

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `file` | query | Yes | Database file name inside the asset folder, e.g. geosite.dat (required). |
| `q` | query | No | Case-insensitive substring filter on the category code. |
| `offset` | query | No | Rows to skip. Defaults to 0. |
| `limit` | query | No | Rows to return, capped at 500. Omit it to return every category — the index is small and the panel filters it client-side. |

### Responses

- **200** — Successful response

## `GET /panel/api/xray/geodata/entries`

One page of the rules inside a category — domain rules typed as domain/full/keyword/regexp for geosite databases, CIDRs for geoip ones.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `file` | query | Yes | Database file name inside the asset folder (required). |
| `code` | query | Yes | Category code, case-insensitive, e.g. google (required). |
| `q` | query | No | Case-insensitive substring filter on the rule value. |
| `offset` | query | No | Rows to skip. Defaults to 0. |
| `limit` | query | No | Rows to return, capped at 500. Defaults to the cap. |

### Responses

- **200** — Successful response

## `POST /panel/api/xray/geodata/validate`

Check routing tokens against the databases on disk and return only the ones that do not resolve. Plain domains and CIDRs are ignored. Each issue carries a reason: syntax, fileMissing or categoryMissing.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `tokens` (string) — Comma-separated routing tokens, e.g. "geosite:google,geosite:blabla". Max 500 per request.
- `kind` (string) — "ip" to parse the tokens as IP rules (geoip:, ext-ip:, leading !). Anything else parses them as domain rules (geosite:, ext-site:).

### Responses

- **200** — Successful response

## `GET /panel/api/xray/outbound-subs`

List all outbound subscriptions (remote URLs that supply additional outbounds), newest first.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/outbound-subs`

Create an outbound subscription. The URL is fetched, parsed into outbounds with stable tags, and merged additively into the running Xray config.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `remark` (string) — Optional display label.
- `url` (string) — Subscription URL (required). Must be a public http(s) address; private/internal targets are blocked unless allowPrivate is true.
- `tagPrefix` (string) — Prefix for generated outbound tags. Defaults to the lowest free "sub<N>-" prefix.
- `userAgent` (string) — Custom User-Agent sent when fetching this subscription. Defaults to "3x-ui-outbound-sub/1.0".
- `updateInterval` (integer) — Seconds between auto-refreshes. Default 600.
- `enabled` (boolean) — Whether the subscription is active. Default true.
- `allowPrivate` (boolean) — Allow the URL to point at a private/internal/loopback address. Default false.
- `allowInsecure` (boolean) — Skip TLS certificate verification when fetching the subscription's URL. Default false.
- `prepend` (boolean) — Place this subscription's outbounds before the manual template outbounds. Default false.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/outbound-subs/{id}`

Update an existing outbound subscription by id. Accepts the same form fields as create.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Subscription id. |

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `remark` (string) — Optional display label.
- `url` (string) — Subscription URL (required). Must be a public http(s) address; private/internal targets are blocked unless allowPrivate is true.
- `tagPrefix` (string) — Prefix for generated outbound tags. Defaults to the lowest free "sub<N>-" prefix.
- `userAgent` (string) — Custom User-Agent sent when fetching this subscription. Defaults to "3x-ui-outbound-sub/1.0".
- `updateInterval` (integer) — Seconds between auto-refreshes. Default 600.
- `enabled` (boolean) — Whether the subscription is active. Default true.
- `allowPrivate` (boolean) — Allow the URL to point at a private/internal/loopback address. Default false.
- `allowInsecure` (boolean) — Skip TLS certificate verification when fetching the subscription's URL. Default false.
- `prepend` (boolean) — Place this subscription's outbounds before the manual template outbounds. Default false.

### Responses

- **200** — Successful response

## `DELETE /panel/api/xray/outbound-subs/{id}`

Delete an outbound subscription by id.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Subscription id. |

### Responses

- **200** — Successful response

## `POST /panel/api/xray/outbound-subs/{id}/del`

Delete an outbound subscription by id (POST alias of DELETE for clients that cannot send DELETE).

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Subscription id. |

### Responses

- **200** — Successful response

## `POST /panel/api/xray/outbound-subs/{id}/refresh`

Force an immediate re-fetch of the subscription and return the parsed outbounds. Signals Xray to reload.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Subscription id. |

### Responses

- **200** — Successful response

## `POST /panel/api/xray/outbound-subs/{id}/move`

Reorder a subscription one step up or down in priority (controls its position in the merged outbounds).

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Subscription id. |

### Request body

Content-Type: `application/x-www-form-urlencoded`

- `dir` (string) — "up" to raise priority, anything else to lower it.

### Responses

- **200** — Successful response

## `POST /panel/api/xray/outbound-subs/parse`

Preview a subscription URL: fetch and parse it into outbounds without persisting anything.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `url` (string) — Subscription URL to preview (required).
- `userAgent` (string) — Custom User-Agent sent while fetching the preview.
- `allowPrivate` (boolean) — Allow a private/internal/loopback URL. Default false.
- `allowInsecure` (boolean) — Skip TLS certificate verification. Default false.

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
