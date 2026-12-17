# Server API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `GET /panel/api/openapi.json`

Serve this API description as an OpenAPI 3 document — the same file that powers the API Docs page. Requires a session or Bearer token like the rest of /panel/api. Useful for generating clients or importing into API tooling.

### Responses

- **200** — Successful response

## `GET /panel/api/server/status`

Real-time machine snapshot: CPU, memory, swap, disk, network IO, load averages, open connections, Xray state. Cached and refreshed every 2 seconds in the background.

### Responses

- **200** — Successful response

## `GET /panel/api/server/fail2banStatus`

Reports whether per-client IP limits can be enforced on this host. The panel uses it to gate the "IP Limit" field, since enforcement depends on Fail2ban being installed.

### Responses

- **200** — Successful response

## `GET /panel/api/server/networkInterfaces`

List network interface names and resolve the primary default-route interface in this panel network namespace. Requires an admin session or admin API token. No addresses or hardware identifiers are returned.

### Responses

- **200** — Successful response

## `GET /panel/api/server/cpuHistory/{bucket}`

Legacy: aggregated CPU history. Use /history/cpu/:bucket instead — same data with a uniform {t, v} shape.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `bucket` | path | Yes | Bucket size in seconds. Allowed: 2, 5, 30, 60, 180, 360, 720, 1440, 2880, 10080. |

### Responses

- **200** — Successful response

## `GET /panel/api/server/history/{metric}/{bucket}`

Aggregated time-series for one system metric. Returns up to 60 {t, v} samples; supported bucket sizes cover windows from 2 minutes up to 7 days.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `metric` | path | Yes | cpu \| mem \| swap \| netUp \| netDown \| pktUp \| pktDown \| diskRead \| diskWrite \| diskUsage \| tcpCount \| udpCount \| online \| load1 \| load5 \| load15. |
| `bucket` | path | Yes | Bucket size in seconds. Allowed: 2, 5, 30, 60, 180, 360, 720, 1440, 2880, 10080. |

### Responses

- **200** — Successful response

## `GET /panel/api/server/overviewHistory/{bucket}`

Aggregated history for all overview charts in one response: up to 60 {t, v} samples for each of cpu, mem, swap, diskUsage, netUp, netDown, tcpCount and udpCount.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `bucket` | path | Yes | Bucket size in seconds. Allowed: 2, 5, 30, 60, 180, 360, 720, 1440, 2880, 10080. |

### Responses

- **200** — Successful response

## `GET /panel/api/server/xrayMetricsState`

Xray runtime metrics state — whether the xray config has a `metrics` block, which expvar keys are flowing, and the current snapshot values for each. Returns an empty state when metrics are not configured.

### Responses

- **200** — Successful response

## `GET /panel/api/server/xrayMetricsHistory/{metric}/{bucket}`

Aggregated history for one Xray runtime metric. Returns up to 60 {t, v} samples for bucket windows up to 7 days.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `metric` | path | Yes | xrAlloc \| xrSys \| xrHeapObjects \| xrNumGC \| xrPauseNs. |
| `bucket` | path | Yes | Bucket size in seconds. Allowed: 2, 5, 30, 60, 180, 360, 720, 1440, 2880, 10080. |

### Responses

- **200** — Successful response

## `GET /panel/api/server/xrayObservatory`

Latest snapshot from the Xray observatory — per-outbound latency, health status, and last-probe time. Only populated when the Xray config has an observatory configured.

### Responses

- **200** — Successful response

## `GET /panel/api/server/xrayObservatoryHistory/{tag}/{bucket}`

Time-series of observatory probe results for one outbound tag. Same {t, v} shape as the other history endpoints.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `tag` | path | Yes | Outbound tag from the observatory config. |
| `bucket` | path | Yes | Bucket size in seconds. Allowed: 2, 5, 30, 60, 180, 360, 720, 1440, 2880, 10080. |

### Responses

- **200** — Successful response

## `GET /panel/api/server/getXrayVersion`

List Xray binary versions available for install on this host.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getPanelUpdateInfo`

Check whether a newer Huzf release is available on GitHub.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getUpdateStatus`

Report the outcome of the most recently launched panel self-update (see POST updatePanel). Compare the returned runId against the one updatePanel returned to tell this run apart from a stale result.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getConfigJson`

Return the assembled Xray config that’s currently running on this host.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getDb`

Stream a full database backup as an attachment: the SQLite .db file on SQLite panels, or a pg_dump custom-format archive (.dump) on PostgreSQL panels. Use as a manual backup.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getMigration`

Stream a cross-engine migration file as an attachment: a .dump (SQL text) on SQLite, or a .db SQLite database built from the live data on PostgreSQL.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getNewUUID`

Generate a fresh UUID v4. Convenience helper for client IDs.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getWebCertFiles`

Return this panel's own web TLS certificate and key file paths. The central panel calls it on a node (via the node API token) so "Set Cert from Panel" fills a node-assigned inbound with paths that exist on the node.

### Responses

- **200** — Successful response

## `GET /panel/api/server/descendants`

Read-only summaries (guid, parentGuid, name, address, status, versions) of the nodes this panel manages. A parent panel calls it on a node (via the node API token) to surface transitive sub-nodes in a chained topology. Counts are computed by the parent, not returned here.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getNewX25519Cert`

Generate a new X25519 keypair for Reality.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getNewmldsa65`

Generate a new ML-DSA-65 keypair. Returns {seed, verify}.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getNewmlkem768`

Generate a new ML-KEM-768 keypair. Returns {seed, client}.

### Responses

- **200** — Successful response

## `GET /panel/api/server/getNewVlessEnc`

Generate VLESS encryption auth options. Returns an auths array each with id, label, encryption, and decryption fields.

### Responses

- **200** — Successful response

## `POST /panel/api/server/stopXrayService`

Stop the Xray binary. All proxies go offline immediately.

### Responses

- **200** — Successful response
- **400** — Error response

## `POST /panel/api/server/restartXrayService`

Reload Xray with the current config. Typically required after structural inbound or routing changes.

### Responses

- **200** — Successful response
- **400** — Error response

## `POST /panel/api/server/installXray/{version}`

Download and install the specified Xray version. Pass "latest" for the newest release.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `version` | path | Yes | Xray tag (e.g. v25.10.31) or "latest". |

### Responses

- **200** — Successful response

## `POST /panel/api/server/updatePanel`

Self-update the panel to the latest version. The server restarts on success. Bearer-token callers need admin or node-admin scope.

### Request body

Content-Type: `application/x-www-form-urlencoded`

- `dev` (boolean) — Override this run's channel. Omit to use the panel's configured channel.

### Responses

- **200** — Successful response

## `POST /panel/api/server/setUpdateChannel`

Toggle the panel update channel between stable and the rolling per-commit dev release. Only effective on dev builds.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `dev` (boolean) — true = dev channel, false = stable.

### Responses

- **200** — Successful response

## `POST /panel/api/server/updateGeofile`

Refresh the default GeoIP / GeoSite data files. Use the /:fileName variant to update one file.

### Responses

- **200** — Successful response

## `POST /panel/api/server/updateGeofile/{fileName}`

Refresh a single Geo file by filename (e.g. geoip.dat, geosite.dat).

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `fileName` | path | Yes | Filename of the data file to refresh. |

### Responses

- **200** — Successful response

## `POST /panel/api/server/logs/{count}`

Return the last N lines of the panel’s own log.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `count` | path | Yes | Number of trailing log lines. |

### Request body

Content-Type: `application/x-www-form-urlencoded`

- `level` (string) — Minimum log level filter.
- `syslog` (boolean) — Read system logs instead of the panel log.

### Responses

- **200** — Successful response

## `POST /panel/api/server/xraylogs/{count}`

Return the last N lines of the Xray process log.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `count` | path | Yes | Number of trailing log lines. |

### Request body

Content-Type: `application/x-www-form-urlencoded`

- `filter` (string) — Keyword filter — only lines containing this string.
- `showDirect` (string) — "true" to include direct (freedom) traffic lines.
- `showBlocked` (string) — "true" to include blocked (blackhole) traffic lines.
- `showProxy` (string) — "true" to include proxy traffic lines.

### Responses

- **200** — Successful response

## `POST /panel/api/server/amneziawglogs/{count}`

Return live AmneziaWG peer activity (handshake, endpoint, transfer) plus the panel’s own AmneziaWG event lines.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `count` | path | Yes | Maximum peer rows and event lines to return. |

### Request body

Content-Type: `application/x-www-form-urlencoded`

- `filter` (string) — Keyword filter — only rows/lines containing this string.

### Responses

- **200** — Successful response

## `POST /panel/api/server/importDB`

Restore the panel DB from an uploaded backup (multipart form, field name "db"). SQLite panels accept a SQLite database (.db) or a SQLite migration dump (.dump); PostgreSQL panels accept a pg_dump archive (.dump), a SQLite database (.db), or a SQLite migration dump. The panel restarts after restore. Destructive.

### Request body (required)

Content-Type: `multipart/form-data`

- `db` (string) — Database backup or migration file to upload.
- `keepHostSettings` (boolean) — Keep this machine's addresses, certificates, node identity, and network traffic interface selection. Default true.

### Responses

- **200** — Successful response

## `POST /panel/api/server/getNewEchCert`

Generate a new ECH (Encrypted Client Hello) keypair and config list for the given SNI.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `sni` (string) — Server Name Indication to generate the ECH config for.

### Responses

- **200** — Successful response

## `POST /panel/api/server/getCertHash`

Compute the hex SHA-256 of a certificate (DER) for pinning (pinnedPeerCertSha256). Provide either a server file path or inline PEM/DER content.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`



### Responses

- **200** — Successful response

## `POST /panel/api/server/getRemoteCertHash`

Run `xray tls ping` against a remote server and return its live leaf-certificate SHA-256 hash(es) for pinning (pinnedPeerCertSha256).

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `server` (string) — Remote server as domain or domain:port (default port 443), e.g. cloudflare-dns.com.
- `allowPrivate` (boolean) — Ping a private/internal/loopback server (LAN, Docker service name). Default false (SSRF guard blocks it and the error response sets obj.privateTarget=true).

### Responses

- **200** — Successful response

## `POST /panel/api/server/scanRealityTarget`

Run a live TLS 1.3 probe against a candidate REALITY target and return a feasibility verdict (TLS 1.3 + h2 + X25519 + trusted certificate) plus the certificate SAN DNS names. A target on a private/loopback address is reported with privateTarget=true and probed only when allowPrivate is set.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `target` (string) — Candidate target as host or host:port (default port 443), e.g. www.cloudflare.com:443.
- `sni` (string) — SNI the handshake sends and the certificate is verified against (the inbound serverNames). Defaults to the target host, which a fronting proxy answers with its default certificate.
- `xver` (integer) — PROXY protocol version the target expects (matches the inbound xver). 0 = none.
- `allowPrivate` (boolean) — Probe a private/internal/loopback target (LAN, Docker service name). Default false (SSRF guard blocks it and the response sets privateTarget=true).

### Responses

- **200** — Successful response

## `POST /panel/api/server/scanRealityTargets`

Probe/discover REALITY targets and return each verdict ranked by feasibility then latency. Each comma-separated token may be a domain (validated with SNI), a bare IP, or a CIDR range (discovered without SNI by reading the certificate domain). When empty, the realityScanCandidates setting is probed (the built-in seed list if that setting is empty).

### Request body

Content-Type: `application/x-www-form-urlencoded`

- `targets` (string) — Optional comma-separated tokens: domain[:port], IP[:port], or CIDR (e.g. 104.16.0.0/24). When omitted, the realityScanCandidates setting is probed (the built-in seed list if that setting is empty).

### Responses

- **200** — Successful response

## `GET /panel/api/server/clientIps`

Fetch the fully aggregated inbound_client_ips database table. Used by nodes to sync recently active IPs across the cluster.

### Responses

- **200** — Successful response

## `POST /panel/api/server/clientIps`

Submit a list of recently active IP timestamps. The panel merges them with the existing database to maintain a unified global IP-limit view.

### Request body (required)

Content-Type: `application/json`

Array of - `clientEmail` (string)
- `ips` (array)

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
