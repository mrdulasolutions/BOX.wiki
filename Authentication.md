# Authentication

How agents authenticate to Box.

The cloud plugin itself doesn't manage auth — it invokes whatever Box MCP your agent runtime has connected. But for users building outside Claude Code / Cowork, or doing custom integrations, the auth choice matters.

## Auth modes Box supports

| Mode | Best for | How it works |
|---|---|---|
| **Client Credentials Grant (CCG)** | Headless / service-account agents | Server-to-server, no user in loop. Box recommends this for agent workflows. |
| **OAuth 2.0 (Authorization Code)** | Per-user agents | Agent acts as the logged-in user. Used by the official Box remote MCP. |
| **JWT** | Legacy enterprise integrations | Works but more complex (keypair rotation). Use CCG instead for new builds. |
| **Developer Token** | Local development / testing only | 60-minute lifetime. Not for production. |

## Recommendation matrix

| Scenario | Recommended auth |
|---|---|
| Cowork / Claude Code user | OAuth via Settings → Connectors → Box (Box's official remote MCP at `mcp.box.com` uses this) |
| Headless agent running on your server | **CCG** |
| Multi-user agent platform (each call as the user) | OAuth |
| CI / batch job | CCG |
| LangChain / LlamaIndex integration in production | CCG |
| Local dev iteration | Developer Token (rotate to OAuth/CCG before deploy) |

## Why CCG for headless

CCG (Client Credentials Grant) is a service-account auth pattern:

- No human in the loop
- No token refresh juggling (Box issues new tokens automatically)
- No keypair management like JWT
- Box explicitly recommends CCG for OpenClaw-style agent workflows ([Box blog post](https://blog.box.com/connecting-openclaw-box-practical-pattern-agent-workflows))

Setup:
1. Create a Box App in the developer console
2. Configure as **Custom App → Server Authentication (Client Credentials Grant)**
3. Get Client ID + Client Secret
4. Box admin authorizes the app for the enterprise
5. Use the credentials in your agent runtime; tokens auto-refresh

## Why OAuth for per-user

OAuth represents the *user*, not the *application*. Every API call is attributed to the authenticated user — audit logs, ACLs, and rate limits all follow them. This is what the official Box remote MCP uses.

Trade-off: needs the user to do an OAuth flow first. Not suitable for fully headless.

## Why NOT JWT for new builds

JWT works but adds operational overhead:
- Keypair generation and rotation
- Token signing implementation
- Subject claim management

CCG is the modern simpler equivalent. Switch to it for new builds.

## Boxs SDKs and auth

Box's SDKs (v10) all support the four auth modes:

| Language | Repo | Auth modes |
|---|---|---|
| Python | `box/box-python-sdk` | Dev Token, OAuth, JWT, CCG |
| Node.js | `box/box-node-sdk` | Dev Token, OAuth, JWT, CCG |
| Java | `box/box-java-sdk` | OAuth, JWT, CCG |
| .NET | `box/box-windows-sdk-v2` | OAuth, JWT, CCG |
| iOS (Swift) | `box/box-ios-sdk` | OAuth |

Use v10 — the older "Next-gen" generated SDKs were merged into v10 in Sept 2025.

## How LangChain / LlamaIndex handle auth

| Framework | Auth modes |
|---|---|
| `langchain-box` | Dev Token, JWT, CCG |
| `llama-index-readers-box` | CCG, JWT, OAuth, Dev Token |

CCG is the most common choice in both because it fits the typical retrieval / loader pattern (headless, recurring fetches).

## Token scopes — same gotcha across modes

OAuth scopes (`root_readwrite`, `ai.readwrite`, `docgen.readwrite`) don't widen on Box tier upgrade. After a plan change, you must:

1. Disconnect the Box MCP / OAuth integration
2. Reconnect, granting any newly-needed scopes

See [[Operational Notes]] Note 2 for the diagnostic flow.

## See also

- [[Box MCP Setup]] — for Claude users (OAuth via official remote MCP)
- [[Framework Integrations]] — LangChain / LlamaIndex specifics
- [[Operational Notes]] Note 2 — stale OAuth after tier upgrade
- [Box CCG guide](https://developer.box.com/guides/authentication/client-credentials)
- [Box SDKs index](https://developer.box.com/sdks-and-tools)
