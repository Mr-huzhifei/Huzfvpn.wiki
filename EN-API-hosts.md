# Hosts API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `GET /panel/api/hosts/list`

List every host across all inbounds, grouped by inbound then ordered by sort order.

### Responses

- **200** — Successful response

## `GET /panel/api/hosts/raw`

List every host row with its numeric id, for id-based pickers such as the per-client host rule override.

### Responses

- **200** — Successful response

## `GET /panel/api/hosts/get/{groupId}`

Fetch a single host group by Group ID.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `groupId` | path | Yes | Host Group ID. |

### Responses

- **200** — Successful response

## `GET /panel/api/hosts/byInbound/{inboundId}`

Fetch one inbound's hosts, grouped by host group.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `inboundId` | path | Yes | Inbound ID. |

### Responses

- **200** — Successful response

## `GET /panel/api/hosts/tags`

Distinct, sorted set of tags used across all hosts.

### Responses

- **200** — Successful response

## `POST /panel/api/hosts/add`

Create a host group on inbounds.

### Request body (required)

Content-Type: `application/json`

```json
{
  "inboundIds": [
    1
  ],
  "remark": "cdn-front",
  "hosts": [
    "cdn.example.com"
  ],
  "port": 8443,
  "security": "same",
  "tags": [
    "CDN"
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/hosts/update/{groupId}`

Replace a host group’s content.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `groupId` | path | Yes | Host Group ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "inboundIds": [
    1
  ],
  "remark": "cdn-front",
  "hosts": [
    "cdn.example.com"
  ],
  "port": 8443,
  "security": "same",
  "tags": [
    "CDN"
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/hosts/del/{groupId}`

Delete a host group.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `groupId` | path | Yes | Host Group ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/hosts/setEnable/{groupId}`

Enable or disable a host group.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `groupId` | path | Yes | Host Group ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "enable": true
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/hosts/reorder`

Set host group sort order by the position of each groupId in the array. IDs must be unique and refer to existing groups; omitted groups follow in their previous order.

### Request body (required)

Content-Type: `application/json`

```json
{
  "ids": [
    "abc-123",
    "def-456"
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/hosts/bulk/add`

Add a host group to inbounds (same as /add).

### Request body (required)

Content-Type: `application/json`

```json
{
  "inboundIds": [
    1,
    2
  ],
  "hosts": [
    "cdn.example.com",
    "cdn2.example.com:443"
  ],
  "remark": "Cloudflare CDN",
  "port": 0,
  "security": "same",
  "isDisabled": false
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/hosts/bulk/setEnable`

Enable or disable many host groups in one call.

### Request body (required)

Content-Type: `application/json`

```json
{
  "ids": [
    "abc-123",
    "def-456"
  ],
  "enable": false
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/hosts/bulk/del`

Delete many host groups in one call.

### Request body (required)

Content-Type: `application/json`

```json
{
  "ids": [
    "abc-123",
    "def-456"
  ]
}
```

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
