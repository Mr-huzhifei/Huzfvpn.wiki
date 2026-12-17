# REALITY watch API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `GET /panel/api/realityWatch/list`

Status of every watched inbound: current target, spares, last check and the switch history.

### Responses

- **200** — Successful response

## `GET /panel/api/realityWatch/status/{id}`

Status of one REALITY inbound.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Responses

- **200** — Successful response

## `POST /panel/api/realityWatch/save/{id}`

Set the spare targets (host[:port], in order of preference, at most 10; the current target is dropped) and whether a dead target is replaced automatically.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "auto": true,
  "spares": [
    "www.example.com:443"
  ]
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/realityWatch/switch/{id}`

Move the inbound to this target now and return its new status. Refused for a node inbound, or unless the target passes the server check and a real REALITY connection. Only target and serverNames change, plus any Hosts of this inbound that pin an old server name.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Inbound ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "target": "www.example.com:443"
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/realityWatch/test`

Check a target from this server and through a real REALITY connection; feasible is false with a reason when either fails.

### Request body (required)

Content-Type: `application/json`

```json
{
  "target": "www.example.com:443"
}
```

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
