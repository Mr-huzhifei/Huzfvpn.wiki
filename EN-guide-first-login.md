# First Login

**语言 / Language:** [English](EN-guide-first-login) · [简体中文](ZH-guide-first-login) · [Русский](RU-guide-first-login) · [فارسی](FA-guide-first-login)


After installation, log in and **secure the panel** before exposing any other
services.

## Open the panel

Use the access URL printed by the installer:

```text
http://<server-ip>:<panel-port>/<web-base-path>
```

The default port is **2053** and the default base path is `/`, but the installer
can choose a random panel port and web base path. Use the actual values printed
at the end of installation.

## Find your credentials

The installer prints a summary and writes the generated credentials to a
root-readable-only file:

```bash title="/etc/huzf/install-result.env (mode 600)"
HUZF_USERNAME=...
HUZF_PASSWORD=...
HUZF_PANEL_PORT=...
HUZF_WEB_BASE_PATH=...
HUZF_ACCESS_URL=...
HUZF_API_TOKEN=...
HUZF_DB_TYPE=sqlite
```

If you missed the output, check the current settings from the server:

```bash
huzf              # open the management menu
huzf settings     # print current settings
```

For Docker, read the generated credentials from the container logs or run:

```bash
docker exec -it <container> huzf setting -show
```

> **Warning:**
> If the panel still uses the default `admin` / `admin`, change those credentials
> before creating any inbounds.

## Change credentials, port, and path

Use strong, unique credentials and consider a non-default port and a long, random
web base path. Change these from Panel Settings or the `huzf` management menu:

- **Reset Username & Password** — sets new credentials and can disable 2FA.
- **Reset Web Base Path** — generates a new path.
- **Change Port** — changes the panel port.

Changing your username or password invalidates existing sessions. If two-factor
authentication was enabled, changing credentials also disables it.

## Two-factor authentication

Huzf supports TOTP codes from apps such as Google Authenticator and Aegis. Enable
2FA in Panel Settings. Signing in then requires a six-digit code as well as the
password, and enabling it forces existing sessions to log in again. Disable it
from the management menu's **Reset Username & Password** action or with:

```bash
huzf setting -resetTwoFactor
```

## Built-in login protection

- **Brute-force limiter:** five failed logins for the same IP/username combination
  within five minutes trigger a 15-minute block.
- **Generic errors:** invalid credentials and 2FA codes use the same error message.
- **Sessions:** the default lifetime is `sessionMaxAge=360` minutes (six hours).
- **LDAP:** can be configured as an authentication fallback in Panel Settings.

## Security checklist

### Use strong, unique credentials

Replace any default or weak username and password.

### Enable two-factor authentication

Require a TOTP code in addition to the password.

### Protect panel traffic with TLS

Use the built-in certificate management or a trusted reverse proxy so the panel
is reachable over HTTPS.

### Restrict network access

Open only the required ports and, where possible, restrict panel access by IP.

> **Note:**
> For a domain and automatic HTTPS, see [Reverse proxy](EN-operations-reverse-proxy).
> For more hardening guidance, see [Security](EN-operations-security).

---
[Wiki home](Home) · [Source: First Login](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/en/guide/first-login.mdx)
