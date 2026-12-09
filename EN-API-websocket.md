# WebSocket API

Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `GET /ws`

Upgrade an HTTP connection to a WebSocket. Requires an authenticated session cookie (Bearer token auth is not supported here). Returns 101 Switching Protocols on success. The server then pushes JSON messages described below.

### Responses

- **101** — Switching Protocols. WebSocket messages use WebSocketEnvelope.
- **401** — No authenticated panel session cookie.

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
