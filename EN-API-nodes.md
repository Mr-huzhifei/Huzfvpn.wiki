# Nodes API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `GET /panel/api/nodes/list`

List every configured node with its connection details, health, and last heartbeat patch.

### Responses

- **200** — Successful response

## `GET /panel/api/nodes/overview`

Read the local panel, unique fleet client counts and sampled remote host telemetry.

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/mtls/ca`

This panel's node-auth CA certificate (public, PEM) to paste into a node's mTLS trust setting. Lazily mints the CA and the master client cert on first call. Pair with setting tlsVerifyMode=mtls on the node.

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/mtls/trustCA`

Set the CA certificate this panel trusts for incoming node-API client certificates (this panel acting as a node). Paste the managing panel's CA (from nodes/mtls/ca). An empty caCert disables it. A non-empty value must be a PEM certificate. Applied on the next panel restart.

### Request body (required)

Content-Type: `application/json`

```json
{
  "caCert": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n"
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/mtls/reloadClient`

Validate the stored master mTLS client credential and invalidate cached transports. Each transport closes its old idle pool and rebuilds with the rotated certificate before its next request.

### Responses

- **200** — Successful response

## `GET /panel/api/nodes/get/{id}`

Fetch a single node by ID.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Node ID. |

### Responses

- **200** — Successful response

## `GET /panel/api/nodes/webCert/{id}`

Fetch a node's own web TLS certificate/key file paths (proxied to the node). Used by the inbound form's "Set Cert from Panel" so a node-assigned inbound gets paths that exist on the node, not the central panel.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Node ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/add`

Register a new remote node. Provide its URL, write-only apiToken, and optional remark / allowPrivateAddress flag. Responses expose hasApiToken only.

### Request body (required)

Content-Type: `application/json`

```json
{
  "name": "de-fra-1",
  "remark": "",
  "scheme": "https",
  "address": "node1.example.com",
  "port": 2053,
  "basePath": "/",
  "apiToken": "abcdef...",
  "clearApiToken": false,
  "enable": true,
  "allowPrivateAddress": false
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/update/{id}`

Replace a node’s connection details. apiToken is write-only: omit it or send an empty string to keep the stored token; set clearApiToken=true to clear it.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Node ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "name": "de-fra-1",
  "remark": "",
  "scheme": "https",
  "address": "node1.example.com",
  "port": 2053,
  "basePath": "/",
  "apiToken": "",
  "clearApiToken": false,
  "enable": true,
  "allowPrivateAddress": false
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/del/{id}`

Delete a node. Inbounds bound to it are not auto-migrated.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Node ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/setEnable/{id}`

Pause or resume traffic sync with this node.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Node ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "enable": true
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/test`

Probe a node without saving it. Uses the body as connection details and returns the same heartbeat snapshot a registered node would have.

### Request body (required)

Content-Type: `application/json`

```json
{
  "scheme": "https",
  "address": "node1.example.com",
  "port": 2053,
  "basePath": "/",
  "apiToken": "abcdef..."
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/certFingerprint`

Connect to the node over HTTPS without verifying its certificate and return the leaf certificate's SHA-256 (base64). Used by the Add/Edit Node dialog to fetch and pin a self-signed certificate. Uses the same body as /test.

### Request body (required)

Content-Type: `application/json`

```json
{
  "scheme": "https",
  "address": "node1.example.com",
  "port": 2053,
  "basePath": "/"
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/inbounds`

Use unsaved node connection details to list the remote inbounds available for selective import.

### Request body (required)

Content-Type: `application/json`

```json
{
  "name": "de-fra-1",
  "scheme": "https",
  "address": "node1.example.com",
  "port": 2053,
  "basePath": "/",
  "apiToken": "abcdef..."
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/probe/{id}`

Probe an existing node, updating its cached health state.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Node ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/restartXray/{id}`

Restart Xray on one enabled, directly configured node. Active Xray connections are interrupted. Uses the node runtime and accepts admin, node-admin or node-sync credentials on the node. A stale heartbeat does not prevent the request.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Node ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/restartPanel/{id}`

Request a restart of the panel and subscription services on one enabled, directly configured node. Requires admin or node-admin credentials on the node; mTLS requires an explicit node-admin bearer token. Success acknowledges scheduling, before the three-second restart delay. A stale heartbeat does not prevent the request. Older nodes may reject node-admin access until upgraded.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Node ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/nodes/updatePanel`

Trigger the official panel self-updater on each given node (downloads the latest release and restarts). Only enabled, online nodes are updated; offline/disabled ones are reported as skipped. Set "dev": true to move the nodes to the rolling per-commit dev channel instead of the latest stable release. Returns a per-node result list.

### Request body (required)

Content-Type: `application/json`

```json
{
  "ids": [
    1,
    2,
    3
  ],
  "dev": false
}
```

### Responses

- **200** — Successful response

## `GET /panel/api/nodes/history/{id}/{metric}/{bucket}`

Aggregated metric history for a node — same shape as /server/history, scoped to one node.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Node ID. |
| `metric` | path | Yes | cpu \| mem. |
| `bucket` | path | Yes | Bucket size in seconds. Allowed: 2, 5, 30, 60, 180, 360, 720, 1440, 2880, 10080. |

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
