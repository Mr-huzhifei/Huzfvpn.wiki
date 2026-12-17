# Clients API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `GET /panel/api/clients/list`

List every client with its attached inbound IDs and traffic record. The reverse field, if set, is returned as a nested JSON object (legacy JSON-encoded-string form is still accepted on write).

### Responses

- **200** — Successful response

## `GET /panel/api/clients/attachCandidates`

List up to 100 clients for the inbound attachment picker. Counts distinguish filtered rows and all eligible clients. A freeze request returns only the eligible count, maximum ID and a scope token covering the eligible IDs that match the given search and group for the chosen source and targets.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `sourceId` | query | No | Restrict candidates to clients on this inbound. |
| `inboundIds` | query | No | Comma-separated target IDs. Required for freeze and if no source ID is specified. |
| `page` | query | No | 1-indexed page, defaults to 1. |
| `search` | query | No | Match email and either comment (with a source) or group. |
| `group` | query | No | Filter by exact group when there is no source. |
| `freeze` | query | No | Freeze the eligible IDs matching search and group, independently of page. |
| `scopeSearch` | query | No | Search a frozen selection was taken under; rows outside it report inScope false. |
| `scopeGroup` | query | No | Group a frozen selection was taken under; rows outside it report inScope false. |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/userSuggestions`

Return up to 50 client emails for the routing rule user picker.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `search` | query | No | Optional case-insensitive substring. Percent and underscore are literal. |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/list/paged`

Filter, sort, and paginate clients on the server. Each item is a slim row (no uuid/password/auth/flow/security/reverse/tgId) so the clients page can ship 25-ish rows in a few KB instead of the full table. The response also includes a summary computed across the full DB row set so dashboard counters stay stable as the user paginates or filters: the *Count fields are exact, while the email arrays beside them stop at 200 entries so the payload does not grow with the panel. Page size capped at 200; fetch /get/:email to obtain the full per-client payload for an edit/info modal.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `page` | query | No | 1-indexed page number. Defaults to 1. |
| `pageSize` | query | No | Rows per page. Defaults to 25, capped at 200. |
| `search` | query | No | Case-insensitive substring match on email, subId, comment, UUID, password, auth or Telegram ID. |
| `filter` | query | No | CSV status buckets: online, active, deactive, depleted or expiring. Values are ORed. |
| `protocol` | query | No | CSV inbound protocols: vmess, vless, trojan, shadowsocks, wireguard, hysteria, http, mixed, tunnel, tun, mtproto or amneziawg. Values are ORed. |
| `inbound` | query | No | CSV positive inbound IDs. Values are ORed; invalid or non-positive IDs are ignored. |
| `sort` | query | No | Sort key. An omitted or unknown value falls back to client ID ascending. |
| `order` | query | No | Sort direction. Only descend selects descending order; otherwise ascending. |
| `expiryFrom` | query | No | Inclusive minimum expiry time in Unix milliseconds. Zero or negative means unset. |
| `expiryTo` | query | No | Inclusive maximum expiry time in Unix milliseconds. Zero or negative means unbounded. |
| `usageFrom` | query | No | Inclusive minimum combined upload and download usage in bytes. Zero means unset. |
| `usageTo` | query | No | Inclusive maximum combined upload and download usage in bytes. Zero means unbounded. |
| `autoRenew` | query | No | on selects clients with an interval or calendar-day reset; off selects clients without either. |
| `hasTgId` | query | No | yes selects clients with a non-zero Telegram ID; no selects clients without one. |
| `hasComment` | query | No | yes selects clients with a non-blank comment; no selects clients without one. |
| `group` | query | No | CSV group names, matched case-insensitively after trimming. Values are ORed. |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/get/{email}`

Fetch one client by email, including the inbound IDs and external config IDs it is attached to.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email (unique identifier). |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/get`

Fetch one client by email, including the inbound IDs and external config IDs it is attached to.

Query-parameter alias for the path endpoint. Use email=. or email=.. to manage legacy reserved names without URL dot-segment normalization.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | query | Yes | Client email (unique identifier). |
| `deleteBinding` | query | No | Internal node push. Resolve the record ID for the expected client identity. |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/get/subId/{subId}`

Fetch clients by subscription ID.

Matches the exact subscription ID and orders results by client ID. Returns an array of the same payloads as GET /clients/get/:email, since multiple clients can share a subscription ID. Includes disabled, expired and unattached clients. An unknown ID returns HTTP 200 with success:false, obj:null and a record-not-found message, matching the email lookup. Requires an admin token or a panel login session.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `subId` | path | Yes | Exact subscription ID (URL-encoded). |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/get/tgId/{tgId}`

Fetch clients by Telegram user ID. Returns an array since multiple clients can share the same Telegram ID.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `tgId` | path | Yes | Telegram user ID (numeric). |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/add`

Create a new client and attach it to one or more inbounds in a single call. Body is JSON. Per-protocol secrets are generated server-side when omitted, so callers can send only the universal fields.

Client email must not be exactly `.` or `..`. Existing reserved-name clients can be read, renamed to a valid name, or deleted using the query-parameter /get, /update and /del aliases. Fields the server fills in when they are omitted — a valid value sent by the caller is never overwritten. Re-adding an email that already exists, with its stored `subId`, reuses the stored `id`, `password`, `auth` and `secret` instead of minting new ones, so the identity stays in sync across its inbounds.

- **VLESS / VMess** — `id`, a fresh UUID
- **Trojan** — `password`
- **Shadowsocks** — `password`. On a `2022-blake3-*` inbound a supplied password that does not base64-decode to the key length of the cipher (16 or 32 bytes) is replaced by a generated key and the call still succeeds, so read the client back if you did not let the server pick. Legacy ciphers keep any non-empty password
- **Hysteria** — `auth`
- **mtproto** — `secret`, a FakeTLS secret derived from the fronting domain of the inbound, or from `www.cloudflare.com` when it has none
- **WireGuard** — `privateKey` and `publicKey` when both are blank, or `publicKey` alone when only a `privateKey` was sent, plus `allowedIPs`: one free `/32` taken from the /24 the existing peers of that inbound already sit in, or from `10.0.0.0/24` when it has none

Accepted on the same body but never generated: `preSharedKey` and `keepAlive` (WireGuard), `adTag` (mtproto).

WireGuard is the only one of these that can fail. Allocation widens the search to the containing /16 before giving up with `inbound <id>: wireguard: no free address available in <scope>`, and an `allowedIPs` supplied by the caller is validated instead of allocated: `inbound <id>: wireguard: allowedIPs entry <entry> overlaps <address> used by another client` when its range overlaps an address or prefix a different client of that same inbound holds, or `... used by a client on <inbound>` when the holder sits on another WireGuard or AmneziaWG inbound. Ranges are compared, not strings, so `10.0.0.9/24` collides with `10.0.0.5/32`; a `/0` entry collides with every address of its family another client holds, and only a `0.0.0.0/0` or `::/0` default route that is already stored (legacy peers) keeps nobody out. Allocation likewise skips every address inside a prefix another client holds. The same validation runs on POST /panel/api/clients/{email}/attach, where a client that already carries an address brings it along.

An `inboundIds` entry that names no existing inbound rejects the whole call before anything is written. Past that, the inbounds are applied concurrently and independently: one that fails no longer stops the others, so a `success:false` response can still have created the client on the rest. Every error names the inbound it came from (`inbound 7: <message>`), and several failures are reported together, one per line. `limitHwid` is applied only when every inbound succeeded, so re-run the call after fixing the failure.

For node-backed inbounds, `obj.nodeResults` reports each affected node. `applied` means the direct peer acknowledged the change with no reported downstream work, `pending` means a locally saved change still needs reconciliation, and `failed` means a local inbound write failed. For several inbounds on one node, the least complete result is reported. `obj.nodePending` is true when any local change still needs reconciliation. The outer `success` continues to report local save success. `obj` is null when no node result is available.

### Request body (required)

Content-Type: `application/json`

```json
{
  "client": {
    "email": "alice@example.com",
    "totalGB": 53687091200,
    "expiryTime": 1735689600000,
    "tgId": 0,
    "limitIp": 0,
    "limitHwid": 0,
    "enable": true
  },
  "inboundIds": [
    3,
    5
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/renewalPreview`

Preview client auto-renewal dates without saving or resetting anything.

Uses the same calendar and catch-up calculation as auto-renew in the panel timezone. resetWeekday is 1 (Monday) to 7 (Sunday), 0 disables weekly mode; it cannot be combined with positive reset or resetDay. Existing resetDay takes precedence over reset. With expiryTime=0, calendar modes suggest a first cutoff but do not activate renewal. Negative expiryTime waits for first-use activation. resetMax and resetCount simulate the existing per-period allowance limit; the preview is informational and does not reserve an allowance or guarantee node availability.

### Request body (required)

Content-Type: `application/json`

- `expiryTime` (integer) — Current cutoff in Unix milliseconds; 0 unlimited, negative first-use duration.
- `reset` (integer) — Fixed interval in days; 0 disabled.
- `resetDay` (integer) — Monthly calendar day 1-31; 0 disabled.
- `resetWeekday` (integer) — Weekly calendar day 1-7 (Monday-Sunday); 0 disabled.
- `resetMax` (integer) — Maximum renewals; 0 unlimited.
- `resetCount` (integer) — Renewals already consumed; defaults to 0.

### Responses

- **200** — Successful response

## `POST /panel/api/clients/update/{email}`

Update an existing client by email. Changes propagate to every attached inbound. Body is the JSON client payload: omitted fields keep their current values, and an explicit zero, empty or null value clears a field, except as noted below.

An omitted `flow` leaves every attached inbound on its own flow. Send `"reverse": null` to remove the reverse tag. Credentials (`id`, `password`, `auth`, `secret`, `subId`) and WireGuard/AmneziaWG `allowedIPs` are never cleared: an empty value keeps the stored one. The inbounds are applied concurrently and independently: one that fails no longer stops the others. Every inbound error names the inbound it came from (`inbound 7: <message>`), and several failures are reported together, one per line. So a `success:false` response can still have applied the edit to the remaining inbounds. The client record is written after the inbounds, so a failure there is reported without an `inbound <id>:` prefix and leaves the inbound edits in place.

For node-backed inbounds, `obj.nodeResults` reports each affected node. `applied` means the direct peer acknowledged the change with no reported downstream work, `pending` means a locally saved change still needs reconciliation, and `failed` means a local inbound write failed. For several inbounds on one node, the least complete result is reported. `obj.nodePending` is true when any local change still needs reconciliation. The outer `success` continues to report local save success. `obj` is null when no node result is available.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Current client email (unique identifier). |

### Request body (required)

Content-Type: `application/json`

```json
{
  "email": "alice@example.com",
  "totalGB": 107374182400,
  "expiryTime": 1767225600000,
  "limitHwid": 2,
  "tgId": 123456789,
  "enable": true
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/update`

Update an existing client by email. Changes propagate to every attached inbound. Body is the JSON client payload: omitted fields keep their current values, and an explicit zero, empty or null value clears a field, except as noted below.

Query-parameter alias for the path endpoint. Use email=. or email=.. to manage legacy reserved names without URL dot-segment normalization. An omitted `flow` leaves every attached inbound on its own flow. Send `"reverse": null` to remove the reverse tag. Credentials (`id`, `password`, `auth`, `secret`, `subId`) and WireGuard/AmneziaWG `allowedIPs` are never cleared: an empty value keeps the stored one. The inbounds are applied concurrently and independently: one that fails no longer stops the others. Every inbound error names the inbound it came from (`inbound 7: <message>`), and several failures are reported together, one per line. So a `success:false` response can still have applied the edit to the remaining inbounds. The client record is written after the inbounds, so a failure there is reported without an `inbound <id>:` prefix and leaves the inbound edits in place.

For node-backed inbounds, `obj.nodeResults` reports each affected node. `applied` means the direct peer acknowledged the change with no reported downstream work, `pending` means a locally saved change still needs reconciliation, and `failed` means a local inbound write failed. For several inbounds on one node, the least complete result is reported. `obj.nodePending` is true when any local change still needs reconciliation. The outer `success` continues to report local save success. `obj` is null when no node result is available.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | query | Yes | Current client email (unique identifier). |

### Request body (required)

Content-Type: `application/json`

```json
{
  "email": "alice@example.com",
  "totalGB": 107374182400,
  "expiryTime": 1767225600000,
  "limitHwid": 2,
  "tgId": 123456789,
  "enable": true
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/del/{email}`

Delete a client by email. Removes it from every attached inbound and drops its traffic record unless keepTraffic=1 is passed.

The inbounds are applied concurrently and independently: one that fails no longer stops the others. Every inbound error names the inbound it came from (`inbound 7: <message>`), and several failures are reported together, one per line. So a `success:false` response can still have removed the client from the remaining inbounds; the client record is kept in that case, so re-running the call retries exactly the leftovers. The record and traffic rows are dropped after the inbounds, so a failure there is reported without an `inbound <id>:` prefix and leaves the client already removed from every inbound.

For node-backed inbounds, `obj.nodeResults` reports each affected node. `applied` means the direct peer acknowledged the change with no reported downstream work, `pending` means a locally saved change still needs reconciliation, and `failed` means a local inbound write failed. For several inbounds on one node, the least complete result is reported. `obj.nodePending` is true when any local change still needs reconciliation. The outer `success` continues to report local save success. `obj` is null when no node result is available. Node sync requests with deleteOutcome=1 and the X-3x-Master-Push header receive an explicit deleteOutcome. Applied and verified_absent acknowledge convergence. Pending keeps the operation queued while runtime or downstream cleanup remains unverified.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email (unique identifier). |
| `deleteOutcome` | query | No | Internal node sync. Pass 1 to request runtime convergence status. |
| `keepTraffic` | query | No | Pass 1 to retain the xray_client_traffic row after deletion. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/del`

Delete a client by email. Removes it from every attached inbound and drops its traffic record unless keepTraffic=1 is passed.

Query-parameter alias for the path endpoint. Use email=. or email=.. to manage legacy reserved names without URL dot-segment normalization. The inbounds are applied concurrently and independently: one that fails no longer stops the others. Every inbound error names the inbound it came from (`inbound 7: <message>`), and several failures are reported together, one per line. So a `success:false` response can still have removed the client from the remaining inbounds; the client record is kept in that case, so re-running the call retries exactly the leftovers. The record and traffic rows are dropped after the inbounds, so a failure there is reported without an `inbound <id>:` prefix and leaves the client already removed from every inbound.

For node-backed inbounds, `obj.nodeResults` reports each affected node. `applied` means the direct peer acknowledged the change with no reported downstream work, `pending` means a locally saved change still needs reconciliation, and `failed` means a local inbound write failed. For several inbounds on one node, the least complete result is reported. `obj.nodePending` is true when any local change still needs reconciliation. The outer `success` continues to report local save success. `obj` is null when no node result is available. The node sync deleteOutcome option works the same as on the path endpoint.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | query | Yes | Client email (unique identifier). |
| `deleteOutcome` | query | No | Internal node sync. Pass 1 to request runtime convergence status. |
| `keepTraffic` | query | No | Pass 1 to retain the xray_client_traffic row after deletion. |

### Responses

- **200** — Successful response

## `DELETE /panel/api/clients/del`

Apply a client delete against the receiver record previously identified by a node push.

Requires the authenticated node push header and the binding returned by GET /clients/get. Replays retain the original record ID. Record ID zero requests absence verification only.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | query | Yes | Client email. |
| `identity` | query | Yes | Expected client identity digest. |
| `recordId` | query | Yes | The previously bound node record ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/{email}/attach`

Attach an existing client to one or more additional inbounds. Body is JSON.

A WireGuard client brings its stored `allowedIPs` into the new inbound instead of being given a fresh address, so the call fails with `inbound <id>: wireguard: allowedIPs entry <entry> overlaps <address> used by another client` when its range overlaps an address or prefix a different client of the target inbound holds. Free the address on that inbound first — see POST /panel/api/clients/add for the full rule. Inbounds are applied independently, so the remaining ones are still attached and a `success:false` response can be partial.

For node-backed inbounds, `obj.nodeResults` reports each affected node. `applied` means the direct peer acknowledged the change with no reported downstream work, `pending` means a locally saved change still needs reconciliation, and `failed` means a local inbound write failed. For several inbounds on one node, the least complete result is reported. `obj.nodePending` is true when any local change still needs reconciliation. The outer `success` continues to report local save success. `obj` is null when no node result is available.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email (unique identifier). |

### Request body (required)

Content-Type: `application/json`

```json
{
  "inboundIds": [
    7,
    9
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/{email}/detach`

Detach a client from one or more inbounds without deleting the client.

The inbounds are applied concurrently and independently: one that fails no longer stops the others. Every inbound error names the inbound it came from (`inbound 7: <message>`), and several failures are reported together, one per line. So a `success:false` response can still have detached the remaining inbounds. Detach writes nothing beyond the inbounds, so every error carries the prefix.

For node-backed inbounds, `obj.nodeResults` reports each affected node. `applied` means the direct peer acknowledged the change with no reported downstream work, `pending` means a locally saved change still needs reconciliation, and `failed` means a local inbound write failed. For several inbounds on one node, the least complete result is reported. `obj.nodePending` is true when any local change still needs reconciliation. The outer `success` continues to report local save success. `obj` is null when no node result is available.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email (unique identifier). |

### Request body (required)

Content-Type: `application/json`

```json
{
  "inboundIds": [
    5
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/{email}/externalLinks`

Replace a client's external links and external subscriptions. Sends the full set; the server replaces all rows. Disabled rows stay saved for editing but are not emitted in generated subscriptions. The owning client's disabled or expired state also stops these rows from being emitted on future subscription fetches; credentials already imported by an app remain valid until the external provider revokes them.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email (unique identifier). |

### Request body (required)

Content-Type: `application/json`

```json
{
  "externalLinks": [
    {
      "kind": "link",
      "value": "vless://uuid@host:443?...#srv",
      "remark": "DE",
      "enable": true,
      "expiryTime": 0
    },
    {
      "kind": "subscription",
      "value": "https://provider.example/sub/abc",
      "remark": "Provider",
      "enable": false,
      "expiryTime": 1767225600000,
      "namePrefix": "[zjh] "
    }
  ]
}
```

### Responses

- **200** — Successful response

## `GET /panel/api/clients/wireguardDevices`

List WireGuard devices and their per-inbound addresses.

The original credentials remain the primary device. Additional devices share their parent client email, traffic quota, expiry and enable state. Keep each device configuration on one device. Device-specific subscriptions use the existing subscription URL with the wgDevice query parameter set to the device ID.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | query | Yes | Client email. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/wireguardDevices`

Create a WireGuard device on every attached WireGuard inbound.

Keys are generated once and each inbound allocates an available tunnel address. All inbounds commit together. The default limit is 5 devices including primary.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | query | Yes | Client email. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "name": "Phone"
}
```

### Responses

- **200** — Successful response

## `PUT /panel/api/clients/wireguardDevices/limit`

Set the maximum number of WireGuard devices.

The limit includes primary and disabled devices. Choose 1 to 32. Values below the current device count are rejected.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | query | Yes | Client email. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "limit": 5
}
```

### Responses

- **200** — Successful response

## `PATCH /panel/api/clients/wireguardDevices/{deviceId}`

Rename or enable a WireGuard device.

The primary device is managed through the parent client. Disabled additional devices retain their reserved addresses.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | query | Yes | Client email. |
| `deviceId` | path | Yes | Additional device UUID. |

### Request body

Content-Type: `application/json`

```json
{
  "name": "Work phone",
  "enable": true
}
```

### Responses

- **200** — Successful response

## `DELETE /panel/api/clients/wireguardDevices/{deviceId}`

Delete an additional WireGuard device and release its address.

The device is removed from every attached WireGuard inbound. Its previously downloaded configuration loses access after the configuration is applied.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | query | Yes | Client email. |
| `deviceId` | path | Yes | Additional device UUID. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/resetAllTraffics`

Reset the up/down counters for every client globally. Quotas and expiry are not affected. Triggers an Xray restart if any counter actually moved.

### Responses

- **200** — Successful response

## `POST /panel/api/clients/delDepleted`

Delete every client whose traffic quota is exhausted (used >= total, when reset is disabled) or whose expiry has passed. Returns the deleted count and triggers an Xray restart when any client was on a running inbound.

### Responses

- **200** — Successful response

## `POST /panel/api/clients/delOrphans`

Delete every client that is not attached to any inbound, along with its traffic record, IP log, HWID devices, and external links. Useful for clearing clients left unattached after their inbounds were removed. Returns the deleted count. Cannot be undone.

### Responses

- **200** — Successful response

## `GET /panel/api/clients/export`

Return every client as a {client, inboundIds, traffic} array — the shape /import accepts — so the payload round-trips straight back through /import. traffic carries the usage counters (up, down, resetCount, lastOnline, lastSubFetch) and is omitted for a client with no traffic row; the quota itself stays in client.totalGB. Clients with no inbound attachment are included with an empty inboundIds list. The UI shows this in a CodeMirror viewer (copy / download); programmatic callers get the array in obj.

### Responses

- **200** — Successful response

## `POST /panel/api/clients/import`

Import clients from a JSON body { "data": "<json>" }, where data is a string-encoded array produced by /export ([{client, inboundIds, traffic}]). Items with inboundIds are created and attached to those inbounds; items with an empty inboundIds list are restored as unattached client records. An optional traffic object restores the usage counters, only for clients this import creates. Existing emails are never overwritten — they are returned in skipped, and their live counters are left untouched. Triggers a single Xray restart at the end if any target inbound was running; a failure while restoring counters still reports success=false after the clients were created.

### Request body (required)

Content-Type: `application/json`

```json
{
  "data": "[{\"client\":{\"email\":\"alice@example.com\",\"enable\":true},\"inboundIds\":[7]}]"
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/bulkAdjust`

Shift expiry and/or traffic quota for many clients in one call. addDays/addBytes may be negative. Clients with unlimited expiry (expiryTime=0) or unlimited traffic (totalGB=0) are skipped for the corresponding field — bulk extend never converts unlimited to limited. A client that was auto-disabled solely because it was depleted (expired or over quota) is automatically re-enabled — locally and on its node — when the adjustment lifts it out of depletion; a manually-disabled or still-depleted client is left disabled. The optional flow directive sets the XTLS flow on every client: "none" clears it, "xtls-rprx-vision"/"xtls-rprx-vision-udp443" set it where the inbound supports it (omit or "" to leave it unchanged). The optional limitHwid sets maximum registered devices (0 = unlimited). The optional adTag sets MTProto Telegram sponsor channel ("none" clears). Alternatively, send externalLinks to append external share links and http(s) subscriptions to each selected client in one transaction. This mode cannot be combined with other adjustments. Existing entries, metadata, and ordering are preserved. Duplicates match (kind, value) per client, including repeated input rows; the first entry wins. Missing clients are not written and appear in skipped. externalLinks.added counts inserted rows, externalLinks.skipped counts duplicate rows across found clients, externalLinks.errors counts missing clients, and adjusted counts clients receiving at least one new row. Validation or database failure aborts the whole append without writes. Repeating an append is idempotent and does not restart Xray.

For node-backed changes, the result can include obj.nodeResults and obj.nodePending alongside the bulk counts and per-email results. A direct acknowledgment with downstream work pending still allows the batch to continue. Send emails for explicit clients or group for server-resolved members. Optionally send an unfiltered remove scopeToken from clientPage to reject stale membership while excluding clients created after the scope was frozen. Clients are checked before their first write. If a client changes groups after its first commit, the adjustment continues for the same client identity. Group responses include skippedCount and at most 20 representative skip records.

### Request body (required)

Content-Type: `application/json`

```json
{
  "emails": [
    "alice",
    "bob"
  ],
  "externalLinks": [
    {
      "kind": "link",
      "value": "vless://uuid@example.com:443",
      "remark": "Backup",
      "enable": true,
      "expiryTime": 0
    },
    {
      "kind": "subscription",
      "value": "https://provider.example/sub",
      "namePrefix": "[provider] ",
      "enable": true,
      "expiryTime": 0
    }
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/bulkEnable`

Enable many clients in one call. Emails are grouped by inbound and applied with a single read-modify-write per inbound; the running Xray (local or remote node) is updated to add each user. Note that enabling a client whose quota is exhausted or whose expiry has passed only flips the flag — the traffic loop will disable it again on the next tick. Returns the changed count and per-email skip reasons.

For node-backed changes, the result can include obj.nodeResults and obj.nodePending alongside the bulk counts and per-email results. A direct acknowledgment with downstream work pending still allows the batch to continue.

### Request body (required)

Content-Type: `application/json`

```json
{
  "emails": [
    "alice",
    "bob"
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/bulkDisable`

Disable many clients in one call. Emails are grouped by inbound and applied with a single read-modify-write per inbound; the running Xray (local or remote node) is updated to remove each user. Returns the changed count and per-email skip reasons.

For node-backed changes, the result can include obj.nodeResults and obj.nodePending alongside the bulk counts and per-email results. A direct acknowledgment with downstream work pending still allows the batch to continue.

### Request body (required)

Content-Type: `application/json`

```json
{
  "emails": [
    "alice",
    "bob"
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/bulkDel`

Delete clients identified by emails or by a server-resolved group. Set keepTraffic to retain client counters.

For node-backed changes, the result can include obj.nodeResults and obj.nodePending alongside the bulk counts and per-email results. A direct acknowledgment with downstream work pending still allows the batch to continue. For group deletion, an unfiltered remove scopeToken from clientPage rejects stale membership before planning. Clients that leave the scope during the operation are skipped. Group responses include skippedCount and at most 20 representative skip records.

### Request body (required)

Content-Type: `application/json`

```json
{
  "emails": [
    "alice",
    "bob"
  ],
  "keepTraffic": false
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/bulkCreate`

Create many clients in one call. Use subIdPrefix to generate a subscription ID with an independent cryptographically random suffix. Omit client.subId or leave it empty on that item. The result includes per-email skip reasons.

For node-backed changes, the result can include obj.nodeResults and obj.nodePending alongside the bulk counts and per-email results. A direct acknowledgment with downstream work pending still allows the batch to continue.

### Request body (required)

Content-Type: `application/json`

```json
[
  {
    "client": {
      "email": "alice@example.com",
      "totalGB": 53687091200,
      "limitHwid": 2
    },
    "inboundIds": [
      7
    ],
    "subIdPrefix": "team"
  },
  {
    "client": {
      "email": "bob@example.com",
      "totalGB": 53687091200,
      "limitHwid": 0
    },
    "inboundIds": [
      7,
      9
    ],
    "subIdPrefix": "team"
  }
]
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/groups/bulkAdd`

Move clients into a group and update every owning inbound's settings in the same transaction.

Send one of emails, inboundId, or selection with the target group. Emails and inboundId can create the group. A picker selection targets an existing group and excludes current members. Explicit selections use clientIds. Frozen selections use scopeToken, the original search and up to 1,000 excludedClientIds. A stale selection makes no changes.

### Request body (required)

Content-Type: `application/json`

```json
{
  "group": "customer-a",
  "inboundId": 7
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/groups/bulkRemove`

Clear group membership and preserve the clients. Use either emails or a selection scoped to the named group.

Explicit selections use clientIds. Frozen selections use scopeToken, the original search and up to 1,000 excludedClientIds. Only members of the selected group are eligible. A stale selection makes no changes.

### Request body (required)

Content-Type: `application/json`

```json
{
  "emails": [
    "alice",
    "bob"
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/bulkAttach`

Attach many existing clients to many inbounds in one call. Each client keeps its identity (email/UUID/password/subId) and a shared traffic row; all clients are added to a target inbound in a single AddInboundClient call. Clients already present on a target are reported under skipped. Explicit email requests return per-email lists. Alternatively submit selection with explicit clientIds or a frozen allMatching scopeToken plus excludedClientIds and the search and group it was frozen under. Scoped requests start a background job and return {jobId}. Poll GET /bulkAttach/:id for counts or a stale-selection error. Newer IDs stay outside the frozen scope. Changes to the frozen membership are rejected before applying changes. Triggers a single Xray restart if any target inbound was running.

For node-backed changes, the result can include obj.nodeResults and obj.nodePending alongside the bulk counts and per-email results. A direct acknowledgment with downstream work pending still allows the batch to continue.

### Request body (required)

Content-Type: `application/json`

```json
{
  "emails": [
    "alice",
    "bob"
  ],
  "inboundIds": [
    7,
    9
  ]
}
```

### Responses

- **200** — Successful response

## `GET /panel/api/clients/bulkAttach/{id}`

Poll a scoped attachment job. The result contains counts per target (attached, skipped, errors); an operation failure sets error instead. Completed results are retained for up to 15 minutes in the running panel process.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Job ID returned by the scoped bulkAttach request. |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/detachCandidates`

Read up to 100 clients currently attached to one inbound. Search matches email or comment. The response includes filtered and attached totals, and marks candidates belonging to an optional frozen scope.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `inboundId` | query | Yes | Source inbound ID. |
| `page` | query | No | 1-indexed page, defaults to 1. |
| `search` | query | No | Email or comment substring. |
| `scopeToken` | query | No | Token from the freeze endpoint. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/detachCandidates/freeze`

Freeze up to 100,000 current memberships of one inbound and return their count and an opaque token. Search does not narrow this selection. Tokens expire after 15 minutes and are held in a bounded in-memory history.

### Request body (required)

Content-Type: `application/json`

```json
{
  "inboundId": 7
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/bulkDetach`

Detach client memberships while keeping records and traffic. Legacy email requests accept multiple inbounds and return detached/skipped/errors lists. Scoped requests take exactly one inbound and either explicit clientIds or a frozen allMatching scopeToken with excludedClientIds. Supply a requestId UUID and reuse it with the same payload when retrying. The scoped response is {jobId}. Poll GET /bulkDetach/:id for progress and counts. Changed memberships are skipped and newly attached clients stay outside a frozen scope.

For node-backed changes, the result can include obj.nodeResults and obj.nodePending alongside the bulk counts and per-email results. A direct acknowledgment with downstream work pending still allows the batch to continue.

### Request body (required)

Content-Type: `application/json`

```json
{
  "emails": [
    "alice",
    "bob"
  ],
  "inboundIds": [
    7,
    9
  ]
}
```

### Responses

- **200** — Successful response

## `GET /panel/api/clients/bulkDetach/{id}`

Poll a scoped detachment job. A completed result reports detached, skipped and failed client counts and whether node reconciliation is pending. Jobs are retained in a bounded in-memory history for up to 15 minutes after completion.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Job ID returned by bulkDetach. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/bulkResetTraffic`

Zero up/down counters for many clients in one call. Loops the single-reset path so each client its quota had disabled is re-enabled across its attached inbounds and pushed to Xray/remote nodes; a client disabled by hand stays disabled. Returns the count of successfully reset clients.

### Request body (required)

Content-Type: `application/json`

```json
{
  "emails": [
    "alice",
    "bob"
  ]
}
```

### Responses

- **200** — Successful response

## `GET /panel/api/clients/groups`

List all client groups with their member counts and the host groups bound to each. Merges persisted groups (rows in client_groups, including empty placeholders) with the distinct group_name values currently set on clients. Sorted alphabetically (case-insensitive).

### Responses

- **200** — Successful response

## `POST /panel/api/clients/groups/{name}/hosts`

Replace the host groups attached to a client group. Clients in this group receive the bound host groups instead of the inbound default host pool; other clients are unaffected. An empty array clears the bindings. Returns the saved host group IDs.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `name` | path | Yes | Group name (URL-encoded). |

### Request body (required)

Content-Type: `application/json`

```json
{
  "hostGroupIds": [
    "cdn-front"
  ]
}
```

### Responses

- **200** — Successful response

## `GET /panel/api/clients/groups/clientPage`

Page through group candidates, members or subscription IDs. Pages are one-based with a fixed size of 100 and an exact total.

Add mode excludes current members. Remove mode selects current members. Links mode selects members with a subscription ID. Search matches email, comment and group. freeze=true returns only the matching count, a scope token and the maximum ID for an add or remove selection. For subsequent pages, send maxId and scopeSearch to mark rows inside the frozen filter.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `group` | query | Yes | Group name. |
| `mode` | query | Yes |  |
| `page` | query | No |  |
| `search` | query | No |  |
| `freeze` | query | No |  |
| `scopeSearch` | query | No |  |
| `maxId` | query | No |  |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/groups/subLinks/export`

Stream all subscription links for a group as tab-separated text. Each row has an email and regular link, followed by a JSON link when enabled.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `group` | query | Yes | Group name. |

### Responses

- **200** — Complete subscription link export.
- **400** — Missing group or subscriptions disabled.

## `GET /panel/api/clients/groups/{name}/emails`

Return just the email list of clients that currently belong to the given group. Useful for fanning a single bulk action over an entire group without round-tripping the full client list.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `name` | path | Yes | Group name (URL-encoded). |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/groups/create`

Create a new group, optionally with host rules bound to it. The group becomes selectable in client forms and the filter drawer even before any client is added to it. Host group IDs are validated before the group is created. Errors if a group with the same name already exists.

### Request body (required)

Content-Type: `application/json`

```json
{
  "name": "customer-a",
  "hostGroupIds": [
    "cdn-front"
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/groups/rename`

Rename a group and optionally replace its host rules in one transaction. The new name is applied to the client_groups row AND propagated to every matching client (both clients.group_name and the client entry inside every owning inbound's settings JSON). Omit hostGroupIds to leave the bindings unchanged; send an empty array to clear them. Returns the number of clients whose label was updated.

### Request body (required)

Content-Type: `application/json`

```json
{
  "oldName": "customer-a",
  "newName": "tier-1",
  "hostGroupIds": [
    "cdn-front"
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/groups/delete`

Remove a group. Deletes the client_groups row and clears the group label from every matching client (both clients.group_name and the inbound settings JSON). The clients themselves are NOT deleted — use /bulkDel after filtering by group for that. Returns the count of clients whose label was cleared.

### Request body (required)

Content-Type: `application/json`

```json
{
  "name": "customer-a"
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/groups/resetTraffic`

Reset only the group-level traffic counter shown on the groups page. Snapshots the current up/down sum of the group's members as a baseline so the group total reads zero, while leaving each client's own counters (and their quotas) untouched. No Xray restart is triggered. Creates the client_groups row if the group exists only as a derived label.

### Request body (required)

Content-Type: `application/json`

```json
{
  "name": "customer-a"
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/resetTraffic/{email}`

Zero out a single client’s up/down counters. Re-enables a client its quota had disabled across every attached inbound and pushes the change to Xray (or the remote node) so depleted users can connect again immediately; a client disabled by hand stays disabled.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/updateTraffic/{email}`

Manually adjust a client’s upload + download counters. Useful for migrations from external accounting systems.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "upload": 1073741824,
  "download": 5368709120
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/ips/{email}`

List source IPs that have connected with the given client’s credentials. Returns an array of "ip (timestamp)" strings.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/clearIps/{email}`

Reset the recorded IP list for a client.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/hwids/{email}`

List registered HWID devices for a client with a short fingerprint and a blocked flag. Bans are scoped to the subscription ID shared by the client. Full hashes are not exposed.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email. |

### Responses

- **200** — Successful response

## `DELETE /panel/api/clients/hwids/{email}`

Clear unblocked HWID registrations for a client so devices can register again. Blocked devices and their bans are preserved.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email. |

### Responses

- **200** — Successful response

## `DELETE /panel/api/clients/hwids/{email}/{id}`

Remove a single unblocked HWID device by its id, freeing one slot under the HWID limit. A blocked device must be unblocked before it can be removed.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email. |
| `id` | path | Yes | Device id, from the list endpoint. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/hwids/{email}/{id}/block`

Block or unblock one device for the client subscription. Send an explicit boolean blocked value. A ban denies subscription bodies for that HWID even with limitHwid=0, does not consume a device slot, and survives clearing devices or changing the limit. It does not revoke copied credentials or identify requests with a different or missing HWID.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email. |
| `id` | path | Yes | Device id, from the list endpoint. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "blocked": true
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/clients/onlines`

List the emails of currently connected clients (last seen within the heartbeat window), deduped across every node.

### Responses

- **200** — Successful response

## `POST /panel/api/clients/onlinesByGuid`

Online client emails grouped by the panelGuid of the node that physically hosts each client. The local panel uses its own GUID; each node (at any depth in a chain) uses its GUID. An empty list means the node reported no online clients. An absent GUID means there is no usable report.

### Responses

- **200** — Successful response

## `POST /panel/api/clients/clientIpsByGuid`

Per-client source IPs grouped by the panelGuid of the node that observed them. Lets the central panel attribute and enforce per-client IP limits using the real visitor IPs each node sees, instead of the address of the intermediate panel it syncs through.

### Responses

- **200** — Successful response

## `POST /panel/api/clients/activeInbounds`

Inbound tags that carried traffic within the heartbeat window, grouped by the hosting node's panelGuid. Use with onlinesByGuid to scope online counts. An empty list means no active tags, an absent GUID means there is no usable report, and null means a confirmed legacy node lacks the activity endpoint. The reserved NUL tag (U+0000) marks a partial report. Inbounds whose tags are absent remain unknown.

### Responses

- **200** — Successful response

## `POST /panel/api/clients/lastOnline`

Map of client email → last-seen unix timestamp.

### Responses

- **200** — Successful response

## `GET /panel/api/clients/traffic/{email}`

Traffic counters for a client identified by email.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email (unique across the panel). |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/usageHistory/{email}`

Usage and change history for one client, behind the edit modal's history button. lifetimeUp/lifetimeDown are every archived window plus the client's live counters; currentUp/currentDown are the still-open window. windows lists the closed cycles, newest first (reason: reset | renew | earlier): one is archived whenever a traffic reset or an auto-renewal zeroes the client's counters, the newest 100 are kept and older ones are folded into a single earlier row, so the lifetime total does not change. nodes is the per-node upload/download accumulated since the last reset. changes is the metadata change log, newest first, capped at the newest 200 rows: one row per changed field (subId, expiry, dataLimit, enable, limitIp, limitHwid, adTag, group, renewalPlan) and a name row for a rename; source is panel | tgbot | auto-renew. A renamed client keeps its history under the new email. The history belongs to the client: once the client is deleted, its history is removed within five minutes. Requires an admin token or a panel login session.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email (unique across the panel). |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/subLinks/{subId}`

Return every protocol URL (vless://, vmess://, trojan://, ss://, hysteria://, hy2://) for clients matching the subscription ID. Same result set as the configured subPath endpoint, but as a JSON array — no base64. When an inbound has streamSettings.externalProxy set, one URL is emitted per external proxy. Empty array when the subId has no enabled clients.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `subId` | path | Yes | Subscription ID, taken from the client's subId field. |

### Responses

- **200** — Successful response

## `POST /panel/api/clients/happLink/{id}`

Generate a fresh Happ crypt5 link locally from the current client subscription URL when Happ link generation is enabled. The panel applies a resource limit of 8192 UTF-8 bytes to the source URL; this is not a Happ client maximum. Longer sources return success: false with msg: happ_source_too_long and obj: null. The source URL is not sent to a generation provider, and the result is not stored or reused.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Stable client record ID. |

### Responses

- **200** — Successful response

## `GET /panel/api/clients/links/{email}`

Return every URL for one client across all attached inbounds, one per advertised endpoint: the managed hosts of the inbound, else its streamSettings.externalProxy entries, else its own address. Supported protocols: vmess, vless, trojan, shadowsocks, hysteria, mtproto. Protocols without a URL form (socks, http, mixed, wireguard, dokodemo, tunnel) contribute nothing.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `email` | path | Yes | Client email (unique identifier). |

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
