# Subscription Balancers API

> 中文入口：[Huzf API 接口总览](ZH-API-Overview)。本页为英文接口明细。


Base path: `/panel/api`. Authentication uses a panel session or a scoped Bearer API token.

## `GET /panel/api/sub-balancers`

List all subscription balancers in sort order, with problems[] advisories.

Each balancer carries a problems[] array of diagnostic advisories: unknown_inbound, disabled_inbound, json_incapable_protocol, inbound_without_clients, hosts_excluded_from_json, no_members. Advisories never change the emitted config — a balancer with no resolvable member is still omitted from the JSON subscription. sort_order asc, id asc.

### Responses

- **200** — Successful response

## `POST /panel/api/sub-balancers`

Create a subscription balancer. It appears in the JSON subscription of every client that sits on at least one selected inbound.

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `remark` (string) — Display label, used as the config remarks (required).
- `strategy` (string) — Balancer strategy: "leastLoad", "leastPing", "roundRobin" or "random". Default "random".
- `inboundIds` (array) — Repeated form keys selecting the member inbounds (required, at least one).
- `memberWeights` (object) — leastLoad only: JSON object mapping inbound id to a static weight > 0, e.g. {"3":0.2}. Lower weight = picked more often; absent ids weigh 1. Rejected for other strategies; entries for unselected inbounds are dropped.
- `sortOrder` (integer) — 1-based position in the subscription list. Default 1.
- `enabled` (boolean) — Whether the balancer is emitted. Default true on create; unchanged when omitted on update.

### Responses

- **200** — Successful response

## `POST /panel/api/sub-balancers/{id}`

Update a balancer by id. Accepts the same form fields as create (full-row update); omitting memberWeights clears stored weights, while omitting enabled keeps its current value.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Balancer id. |

### Request body (required)

Content-Type: `application/x-www-form-urlencoded`

- `remark` (string) — Display label, used as the config remarks (required).
- `strategy` (string) — Balancer strategy: "leastLoad", "leastPing", "roundRobin" or "random". Default "random".
- `inboundIds` (array) — Repeated form keys selecting the member inbounds (required, at least one).
- `memberWeights` (object) — leastLoad only: JSON object mapping inbound id to a static weight > 0, e.g. {"3":0.2}. Lower weight = picked more often; absent ids weigh 1. Rejected for other strategies; entries for unselected inbounds are dropped.
- `sortOrder` (integer) — 1-based position in the subscription list. Default 1.
- `enabled` (boolean) — Whether the balancer is emitted. Default true on create; unchanged when omitted on update.

### Responses

- **200** — Successful response

## `DELETE /panel/api/sub-balancers/{id}`

Delete a balancer by id.

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Balancer id. |

### Responses

- **200** — Successful response

## `POST /panel/api/sub-balancers/{id}/del`

Delete a balancer by id (POST alias of DELETE for clients that cannot send DELETE).

| Parameter | In | Required | Description |
| --- | --- | --- | --- |
| `id` | path | Yes | Balancer id. |

### Responses

- **200** — Successful response

---
[Wiki home](Home) · [OpenAPI specification](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json)
