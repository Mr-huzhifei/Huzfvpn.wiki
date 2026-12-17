# Huzf API 接口总览

**语言 / Language:** [简体中文](ZH-API-Overview) · [English](EN-API-Overview)


Huzf 提供以 `/panel/api` 为根路径的 HTTP API，可用于管理客户端、入站、节点和面板设置。详细接口列表目前以英文维护；本页提供中文入口、鉴权说明和安全要点。

> **版本提示：** API 会随 Huzf 版本演进。请以你正在运行的面板版本及其 OpenAPI 描述为准；升级后检查自动化脚本是否仍兼容。

## 快速入口

| 主题 | 文档 |
|:--|:--|
| 登录、会话与 CSRF | [Authentication API](EN-API-authentication) |
| API Token 创建、权限范围与管理 | [API Tokens](EN-API-api-tokens) |
| 客户端与分组 | [Clients API](EN-API-clients) |
| 入站与客户端流量 | [Inbounds API](EN-API-inbounds) |
| 多节点管理 | [Nodes API](EN-API-nodes) |
| 域名与主机配置 | [Hosts API](EN-API-hosts) |
| 面板设置与服务状态 | [Settings API](EN-API-settings) · [Server API](EN-API-server) |
| 订阅服务与均衡器 | [Subscription Server API](EN-API-subscription-server) · [Subscription Balancers API](EN-API-subscription-balancers) |
| WebSocket、MCP 与 Xray 设置 | [WebSocket API](EN-API-websocket) · [MCP API](EN-API-mcp) · [Xray Settings API](EN-API-xray-settings) |
| 其他接口 | [Backup API](EN-API-backup) · [REALITY watch API](EN-API-reality-watch) |

## 鉴权方式

API 支持以下两种方式，具体权限由部署配置及请求身份决定：

1. **面板会话**：通过登录接口建立会话。浏览器会话执行写操作时，还需要正确处理 CSRF Token；参阅[认证接口说明](EN-API-authentication)。
2. **Scoped Bearer API Token**：在请求的 `Authorization` Header 中携带令牌。建议为自动化创建权限范围尽可能小、有效期明确的专用 Token；令牌只在创建时返回明文，需立即妥善保存。

不要把真实 Token、Cookie、CSRF 值或含凭据的请求样例提交到 Wiki、Issue、截图或日志。排查时请使用已脱敏的占位值。

## 接口描述与调用前检查

- API 根路径为 `/panel/api`；接口所需 HTTP 方法、参数、请求体及响应请查看相应接口页。
- 仓库维护的 [OpenAPI JSON](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/public/openapi.json) 可用于生成客户端或在兼容工具中检查接口定义；它可能对应仓库当前版本，不一定与旧版面板完全一致。
- 对写操作和批量操作，先核对目标对象、权限范围和副作用；在测试环境或少量对象上验证后再自动化。
- 遇到鉴权失败时，先确认部署版本、Token 是否启用及 Scope 是否匹配；不要在脚本中硬编码管理员密码。

---

[Wiki 首页](Home) · [中文首页](ZH-Home) · [English API overview](EN-API-Overview) · [源代码与版本](https://github.com/Mr-huzhifei/Huzfvpn)
