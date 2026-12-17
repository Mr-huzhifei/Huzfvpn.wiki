# Authentication API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `POST /login`

Authenticate with username + password and receive a session cookie. Required before any cookie-based API call.

### Request body (required)

Content-Type: `application/json`

```json
{
  "username": "admin",
  "password": "admin",
  "twoFactorCode": "123456"
}
```

### Responses

- **200** — Successful response
- **400** — Error response

## `POST /logout`

Clear the session cookie. Requires the CSRF header for browser sessions.

### Responses

- **200** — Successful response

## `GET /csrf-token`

Mint a CSRF token for the current session. The SPA replays it in the X-CSRF-Token header on unsafe requests. Bearer-token callers can skip this — the middleware short-circuits CSRF for authenticated API requests.

### Responses

- **200** — Successful response

## `POST /getTwoFactorEnable`

Returns whether 2FA is enabled on the panel — used by the login page to decide whether to show the OTP field.

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
