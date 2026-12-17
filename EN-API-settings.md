# Settings API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `POST /panel/api/setting/all`

Return every panel setting: web server, Telegram bot, subscription, security, LDAP. The full JSON blob that the Settings page edits.

### Responses

- **200** — Successful response

## `POST /panel/api/setting/defaultSettings`

Return the computed default settings based on the request host. Useful to preview what a fresh install would use.

### Responses

- **200** — Successful response

## `POST /panel/api/setting/factoryDefaults`

Return the shipped (factory) default value per browser-safe setting key, so clients can tell a stored value apart from the default it would fall back to. Per-install material (secret, panelGuid, mTLS keys) and credential fields are never included.

### Responses

- **200** — Successful response

## `POST /panel/api/setting/update`

Persist every setting at once. The body mirrors the shape returned by /all. Invalid values (bad ports, missing cert pairs, etc.) are rejected before write.

### Request body (required)

Content-Type: `application/json`

object

### Responses

- **200** — Successful response

## `POST /panel/api/setting/validateRegex`

Validate any regular expression with the backend Go RE2 compiler without saving it.

### Request body (required)

Content-Type: `application/json`

```json
{
  "regex": "(?m)^general-purpose$"
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/setting/updateUser`

Change the panel admin username and password. Requires the current credentials for verification. The session is refreshed with the new values on success.

### Request body (required)

Content-Type: `application/json`

```json
{
  "oldUsername": "admin",
  "oldPassword": "admin",
  "newUsername": "newadmin",
  "newPassword": "newpass"
}
```

### Responses

- **200** — Successful response

## `POST /panel/api/setting/restartPanel`

Restart the entire Huzf process after a 3-second grace period. The connection drops immediately; the panel comes back online ~5-10 seconds later.

The answer names the listener that took the call (port, tls) and the one the restarted panel opens (nextPort, nextTls), with XUI_PORT and an unloadable certificate pair already applied. A client reaching the panel through a proxy or a port mapping compares port and tls with the address it used, and follows a change only where they match.

### Responses

- **200** — Successful response

## `POST /panel/api/setting/testSmtp`

Test SMTP connection with stage-by-stage reporting (connect, auth, send). Returns structured result with stage and message.

### Responses

- **200** — Successful response

## `POST /panel/api/setting/testTgBot`

Test Telegram bot connection by sending a test message to the configured chat.

### Responses

- **200** — Successful response

## `POST /panel/api/setting/tgBotCapabilities`

Report what the configured bot can do. Inline mode is a BotFather switch, so the panel warns when it is off.

### Responses

- **200** — Successful response

## `POST /panel/api/setting/testDiscord`

Test Discord bot connection by sending a test embed to the configured channel.

### Responses

- **200** — Successful response

## `POST /panel/api/setting/testWechat`

Send a text test notification using the saved WeChat destination. Supports WeCom group robots and compatible personal WeChat webhook gateways. Requires WeChat notifications to be enabled.

### Responses

- **200** — Successful response

## `GET /panel/api/setting/getDefaultJsonConfig`

Return the built-in default Xray JSON config template that ships with this panel version.

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
