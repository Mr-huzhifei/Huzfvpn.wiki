# Inbounds API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `GET /panel/api/inbounds/list`

List every inbound owned by the authenticated user, including each inbound’s clientStats traffic counters. settings, streamSettings, and sniffing are returned as nested JSON objects (no escaped strings); legacy callers that send them back as JSON-encoded strings are still accepted on write.

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/move/{id}/preview`

Check a disabled inbound move and return the endpoints, client count and confirmation digest.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes |  |

### Request body (required)

Content-Type: `application/json`

- `destinationId` (integer)

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/move/{id}/reserve`

Reserve an inbound using the confirmed preview digest. Destination ID zero selects the master.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes |  |

### Request body (required)

Content-Type: `application/json`

- `destinationId` (integer)
- `snapshotDigest` (string)

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/move/{id}/status`

Read the latest move of an inbound owned by the signed-in user.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes |  |

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/move/operation/{operation}/start`

Queue a reserved move. The resulting inbound remains disabled.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `operation` | path | Yes |  |

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/move/operation/{operation}/cancel`

Cancel a reservation or safely abort before source quiescence.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `operation` | path | Yes |  |

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/move/operation/{operation}/recover`

Check the bound participant evidence and resume a move when the uncertain step is verified.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `operation` | path | Yes |  |

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/move/enroll/{id}`

Use the configured node-admin credential to enroll this panel as a move coordinator on the selected node.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes |  |

### Responses

- **200** — Successful response

## `GET /panel/api/inboundMovePeer/identity`

Internal node protocol. Read the participant ID, incarnation, and protocol version.

### Responses

- **200** — Successful response

## `POST /panel/api/inboundMovePeer/enroll`

Internal node protocol. Enroll a coordinator using a node-admin credential.

### Responses

- **200** — Successful response

## `POST /panel/api/inboundMovePeer/preflight`

Internal node protocol. Check that the authenticated participant can stage or release the inbound.

### Responses

- **200** — Successful response

## `POST /panel/api/inboundMovePeer/reserve`

Internal node protocol. Bind a move to an exact local resource.

### Responses

- **200** — Successful response

## `POST /panel/api/inboundMovePeer/apply`

Internal node protocol. Apply one bound disabled move step and return evidence.

### Responses

- **200** — Successful response

## `POST /panel/api/inboundMovePeer/status`

Internal node protocol. Read the receipt of an authenticated operation.

### Responses

- **200** — Successful response

## `POST /panel/api/inboundMovePeer/recoveryStatus`

Internal node protocol. Read authenticated epoch and recovery evidence.

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/trafficSnapshot`

Internal node sync v1: complete raw local counters and online state on every poll. Send the last validated revision to omit unchanged structure. Omitted structure requires a matching cached catalog; a present structure with empty arrays is authoritative. Uses admin, node-admin or node-sync authorization.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `revision` | query | No | Opaque revision of the last validated complete catalog. Omit when no catalog is cached. |

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/list/slim`

Same shape as /list but with settings.clients[] stripped down to {email, enable, comment} and ClientStats not enriched with UUID/SubId. Use this for list pages; fetch /get/:id when you need the full per-client payload (uuid, password, flow, ...).

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/catalog`

List inbound metadata for the authenticated user. Returns id, tag, remark, listen, protocol, and port for remote ID lookup and reconciliation.

Available to panel sessions, admin, node-admin, and node-sync tokens. The catalog queries only metadata columns. An empty catalog is returned as an empty array.

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/options`

Lightweight picker projection of the authenticated user’s inbounds. Returns id, remark, tag, protocol, port, a server-computed tlsFlowCapable flag (true for VLESS on TCP with tls or reality, or on XHTTP with VLESS encryption / vlessenc enabled), and ssMethod (the Shadowsocks cipher, empty for non-Shadowsocks inbounds — used by the client UI to generate a valid Shadowsocks 2022 PSK). Use this for dropdowns and attach pickers — it skips settings, streamSettings, and clientStats so the payload stays small even on panels with thousands of clients.

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/amneziawgKernelReadiness`

Whether this host can run an AmneziaWG inbound on the kernel module. Returns ready, host blocker codes (root/tools/module/nft), and the command that fixes them. Saving an inbound also checks its features and rejects IPv6, port forwarding, routeThroughXray, or a pinned listen address that the kernel backend cannot honor.

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/allLinks`

Return every protocol URL (vless://, vmess://, trojan://, ss://, hysteria://, mtproto) across all inbounds and all of their clients. Links are rendered through the subscription engine, so the configured remark template (name-only display part) is applied per client — the same output the client info/QR pages use. Protocols without a URL form (socks, http, mixed, wireguard, dokodemo, tunnel) contribute nothing. Used by the panel’s "Export all inbound links" action.

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/get/{id}`

Fetch a single inbound by numeric ID.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/{id}/info`

Load inbound information and the first compatible client or a page of up to 50 tunnel peers.

Uses the authenticated panel user’s inbound. WireGuard reads the current clients array or the legacy peers array. AmneziaWG reads clients. Peer pages preserve stored order and return the total peer count and absolute offset.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |
| `page` | query | No |  |

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/{id}/peerExport`

Stream the source pages for a WireGuard or AmneziaWG peer export.

Returns newline-delimited InboundInfoPage objects from one stored snapshot. Each contains at most 50 peers. Export consumers must check offsets and the total before publishing a completed download.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Responses

- **200** — Ordered peer pages from one inbound snapshot.
- **400** — Invalid inbound or no tunnel peers available for export.

## `POST /panel/api/inbounds/add`

Create a new inbound. Send the full inbound payload (protocol, port, settings, streamSettings, sniffing, remark, expiryTime, total, enable). settings, streamSettings, and sniffing may be sent as nested JSON objects (preferred) or as JSON-encoded strings (legacy). VLESS empty fallback arrays are normalized away; nonempty fallbacks cannot be combined with active server decryption.

### Request body (required)

Content-Type: `application/json`

```json
{
  "enable": true,
  "remark": "VLESS-443",
  "listen": "",
  "port": 443,
  "protocol": "vless",
  "expiryTime": 0,
  "total": 0,
  "settings": {
    "clients": [
      {
        "id": "...",
        "email": "user1"
      }
    ],
    "decryption": "none"
  },
  "streamSettings": {
    "network": "tcp",
    "security": "reality",
    "realitySettings": {
      "show": false,
      "dest": "..."
    }
  },
  "sniffing": {
    "enabled": true,
    "destOverride": [
      "http",
      "tls"
    ]
  }
}
```

### Responses

- **200** — Successful response
- **400** — Error response

## `POST /panel/api/inbounds/del/{id}`

Delete an inbound by ID. Also removes its associated client stats rows.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/bulkDel`

Delete many inbounds in one call. Processes the list sequentially; failures are reported per id and the rest still proceed. Restarts xray at most once.

### Request body (required)

Content-Type: `application/json`

```json
{
  "ids": [
    1,
    2,
    3
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/update/{id}`

Replace an inbound’s configuration. Body shape mirrors /add, but the inbound keeps its stored client list and enable flag: settings.clients and enable in the body are ignored. Manage clients through the /panel/api/clients endpoints and toggle the inbound with /setEnable. Remove effective fallback rules before enabling VLESS server decryption.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "enable": true,
  "remark": "VLESS-443",
  "listen": "",
  "port": 443,
  "protocol": "vless",
  "expiryTime": 0,
  "total": 0,
  "settings": {
    "clients": [
      {
        "id": "...",
        "email": "user1"
      }
    ],
    "decryption": "none"
  },
  "streamSettings": {
    "network": "tcp",
    "security": "reality",
    "realitySettings": {
      "show": false,
      "dest": "..."
    }
  },
  "sniffing": {
    "enabled": true,
    "destOverride": [
      "http",
      "tls"
    ]
  }
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/setEnable/{id}`

Toggle only the enable flag without serialising the whole settings JSON. Recommended for UI switches on large inbounds.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "enable": false
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/{id}/guardedRemark`

Reconcile the remark of an independent inbound during a pending node delete.

Internal master-to-node operation. The receiver checks the expected tag, local ownership and stored client memberships before saving the remark. An ambiguous scope or matching pending client returns HTTP 200 with success:false and obj.deleteFenceBlocked:true. The operation leaves client attachments and the running core intact.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID on the receiver. |
| `X-3x-Master-Push` | header | Yes | Required on a master push. |

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `tag` (string) — Expected receiver inbound tag.
- `remark` (string) — Desired remark. Omit or pass an empty string to clear it.
- `deleteFenceEmail` (array) — Pending client emails on this receiver. Send one to 64 repeated form values.

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/{id}/subSortIndex`

Set only the subscription sort order. Reads the stored inbound, so a reorder cannot carry a stale client list over a concurrent edit.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "subSortIndex": 2
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/{id}/resetTraffic`

Zero out upload + download counters for a single inbound. Does not touch per-client counters.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/{id}/delAllClients`

Remove every client attached to a single inbound while keeping the inbound itself. Collects emails from settings.clients[] and feeds them into the optimized bulk-delete path (runtime user removal + traffic-row cleanup + SyncInbound). Destructive and cannot be undone.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/resetAllTraffics`

Reset upload + download counters on every inbound. Destructive — accounting history is lost.

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/import`

Bulk-import an inbound from a JSON blob (e.g. one exported via the UI). The body uses form encoding with a single "data" field. VLESS fallback validation is identical to /add.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `data` (string) — JSON-encoded inbound payload.

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/pushClientTraffics`

Receive a master panel's aggregated per-client usage, keyed by the master's GUID. Stored in a side table used only for the UI display overlay and local quota enforcement — never folded into the local counters that masters poll, so delta accounting stays intact. Called panel-to-panel by the node traffic sync job.

### Request body (required)

Content-Type: `application/json`

```json
{
  "masterGuid": "9f6c2d-…",
  "traffics": [
    {
      "email": "alice",
      "up": 1048576,
      "down": 2097152
    }
  ]
}
```

### Responses

- **200** — Successful response

## `GET /panel/api/inbounds/{id}/fallbacks`

List the fallback rules attached to a master VLESS/Trojan TCP-TLS inbound. Each rule links one child inbound (the dest) to optional SNI/ALPN/path/dest/xver match criteria. When dest is empty the child inbound's listen+port is used.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Master inbound ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/inbounds/{id}/fallbacks`

Replace the entire fallback list for a master inbound. Body is JSON. Nonempty lists require TCP with TLS/REALITY and no active VLESS server decryption. An empty list can remove rules even from an incompatible inbound. Triggers an Xray restart.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Master inbound ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "fallbacks": [
    {
      "childId": 11,
      "path": "/vlws",
      "xver": 2
    },
    {
      "childId": 12,
      "alpn": "h2",
      "dest": "8443"
    }
  ]
}
```

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
