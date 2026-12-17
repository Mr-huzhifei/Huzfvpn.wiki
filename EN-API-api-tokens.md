# API Tokens API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `GET /panel/api/setting/apiTokens`

List every API token, enabled or not. The token value is never returned — only metadata.

### Responses

- **200** — Successful response

## `POST /panel/api/setting/apiTokens/create`

Mint a scoped API token. The server-generated plaintext is returned only once and stored as a hash.

### Request body (required)

Content-Type: `application/json`

```json
{
  "name": "central-panel-a",
  "scope": "node-admin",
  "expiresAt": 1798761600000
}
```

### Responses

- **200** — Successful response
- **400** — Error response

## `POST /panel/api/setting/apiTokens/delete/{id}`

Permanently delete a token. Any caller using it stops authenticating immediately.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Token row ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "expectedScope": "node-sync"
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/setting/apiTokens/setEnabled/{id}`

Toggle a token enabled/disabled without deleting it. Disabled tokens are rejected by checkAPIAuth on the next request.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Token row ID. |

### Request body (required)

Content-Type: `application/json`

```json
{
  "enabled": false,
  "expectedScope": "node-sync"
}
```

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
