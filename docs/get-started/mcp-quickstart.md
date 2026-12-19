---
id: mcp-quickstart
title: MCP Quickstart
sidebar_label: MCP Quickstart
sidebar_position: 3
description: Put an MCP server behind HelixID in five minutes, with the order-management sample — per-tool scopes, 401 discovery and a denied refund.
---

# MCP Quickstart

In five minutes you will run an MCP server whose tools are protected by [`@helixid/mcp-middleware`](../sdk/mcp.md), and
watch it refuse a tool call that lacks the right scope. Nothing to sign up for and no OAuth server: the sample's
demo mode accepts two fixed tokens on your own machine.

The sample is an order-management server with two tools:

| Tool | Scope it needs | What it does |
| --- | --- | --- |
| `lookup_order` | `orders:read` | Returns an order by id |
| `refund_order` | `orders:admin` | Refunds an order in full |

## 1. Run the sample

You need Node `^20.19.0 || >=22.12.0` and pnpm 9. The sample lives in the `helix-sdk-js` repository, at
`mcp-middleware/examples/order-management`.

```bash
git clone https://github.com/helixid/helix-sdk-js.git
cd helix-sdk-js
pnpm install
pnpm --filter @helixid/example-mcp-order-management... build
pnpm --filter @helixid/example-mcp-order-management demo
```

The server prints its address, then what is on and off:

```text
order-management MCP server on http://localhost:3700/mcp
  KYA-OS proofs: off (set SERVICE_DID)
  OAuth:       DEMO tokens demo-reader, demo-admin, demo-agent, demo-agent-2
  Audit:       off (set HELIX_API_KEY + SERVICE_DID, or AUDIT_LOG_FILE)
  Identity:    off (set PUBLIC_ORIGIN)
  Consent:     off (set KYAOS_HELIX_CONSENT_URL or KYAOS_AUTHORIZATION_URL)
  KYA-OS:      off (set SERVICE_SIGNING_KEY)
  Discovery:   off (set SERVICE_DID)
  Downstream:  off (set KYAOS_DOWNSTREAM_URL); forwards accepted from any service
```

Demo mode (`DEMO_MODE=1`, which the `demo` script sets) accepts fixed bearer tokens. `demo-reader` holds `orders:read`;
`demo-admin` holds `orders:read` and `orders:admin`. `demo-agent` and `demo-agent-2` stand for agents with a passport (a DID) and
`orders:read` only, for trying the `needs_authorization` flow. Demo mode only starts on a loopback `HOST`, and not
together with `OAUTH_ISSUER` or `OAUTH_ISSUERS`.

## 2. Call a tool with no credentials

In a second terminal:

```bash
MCP=http://localhost:3700/mcp
H=(-H 'content-type: application/json' -H 'accept: application/json, text/event-stream')

curl -i "${H[@]}" $MCP -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
  "params":{"name":"lookup_order","arguments":{"orderId":"ORD-1001"}}}'
```

```text
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer resource_metadata="http://localhost:3700/.well-known/oauth-protected-resource/mcp", KyaOS resource_metadata="http://localhost:3700/.well-known/oauth-protected-resource/mcp"
```

The tool never ran. The `WWW-Authenticate` header names both kinds of caller — an OAuth bearer token or a HelixID agent's
signed request proof — and points at the server's [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) metadata, which is
how a standard MCP OAuth client discovers where to get a token:

```bash
curl -s http://localhost:3700/.well-known/oauth-protected-resource/mcp
```

## 3. Read with the reader's token

```bash
curl "${H[@]}" -H 'authorization: Bearer demo-reader' $MCP -d '{"jsonrpc":"2.0","id":2,"method":"tools/call",
  "params":{"name":"lookup_order","arguments":{"orderId":"ORD-1001"}}}'
```

The order comes back as JSON text in the tool result, with `"status": "shipped"`.

## 4. Try to refund with the same token

```bash
curl -i "${H[@]}" -H 'authorization: Bearer demo-reader' $MCP -d '{"jsonrpc":"2.0","id":3,"method":"tools/call",
  "params":{"name":"refund_order","arguments":{"orderId":"ORD-1001","reason":"damaged"}}}'
```

```text
HTTP/1.1 403 Forbidden
www-authenticate: Bearer error="insufficient_scope", error_description="Required scope: orders:admin", scope="orders:admin", ...
```

The reader is authenticated but lacks `orders:admin`, so the refund is refused before the tool runs. The challenge names
the scope the tool requires (`scope="orders:admin"`), so an OAuth client can request it and retry. A tool that is not
in the server's scope map at all — say `delete_order` — is refused the same way: the map is deny-by-default.

## 5. Refund as the admin

```bash
curl "${H[@]}" -H 'authorization: Bearer demo-admin' $MCP -d '{"jsonrpc":"2.0","id":4,"method":"tools/call",
  "params":{"name":"refund_order","arguments":{"orderId":"ORD-1001","reason":"damaged"}}}'
```

The order comes back `"status": "refunded"`. Run it again and the tool itself answers that the order was already
refunded: that is business logic, not authorization. Orders live in memory and reset when the server restarts.

## Next steps

All settings are environment variables; the sample's README lists every one. Run the sample with `start` instead of
`demo` once you drop demo mode:

```bash
SERVICE_DID=did:web:orders.example pnpm --filter @helixid/example-mcp-order-management start
```

- **HelixID agents.** Set `SERVICE_DID` to the server's DID. Every tool call that carries an agent's request proof is
  then verified in the server's own process: the proof, the agent's base visas (capability attestations,
  `CapabilityAttestationCredential`), its chain and their revocation status. The HelixID API is not asked per call.
  Every tool demands level `L3` by default; `KYAOS_MINIMUM_LEVEL` and `KYAOS_TOOL_LEVELS` (`lookup_order=L2`) change
  that. `KYAOS_TRUSTED_ISSUERS` (default `*`), `KYAOS_TRUSTED_ROOTS` and `KYAOS_MAX_CHAIN_LENGTH` (default 10) tune the verifier.
- **The audit log.** Set `HELIX_API_KEY` to the service's API key, together with `SERVICE_DID`: the sample refuses to
  start with the key alone. Audit goes to `https://api.helixid.dev`, and also to `HELIX_API_URL` when that is a
  different address. For a local run set `DEFAULT_HELIX_API_URL` to your local server, so nothing is sent to the hosted
  API. At startup the server prints `HelixID: audit OK` or the exact reason. A failed audit write logs a warning and
  the tool call still runs.
- **Signed answers.** Set `SERVICE_SIGNING_KEY` (the Ed25519 private key, hex, that `SERVICE_DID`'s document lists as
  `key-1`). The server then adds the `_kyaos_handshake` tool and signs a response proof on every tool call outcome.
  `KYAOS_PUBLIC_ORIGIN`, `KYAOS_CLOCK_SKEW_SECONDS`, `KYAOS_SESSIONS` and `KYAOS_SESSION_TTL_MINUTES` tune it.
  `GET /.well-known/mcp` serves the discovery document whenever `SERVICE_DID` is a `did:web` or `did:key`.
- **Several instances.** Set `KYAOS_NONCE_STORE=redis` with `KYAOS_REDIS_URL`, or `KYAOS_NONCE_STORE=dynamo` with
  `KYAOS_DYNAMO_TABLE`, so every instance shares one replay store. In this sample the `KYAOS_*` session settings,
  `KYAOS_NONCE_STORE` included, need `SERVICE_SIGNING_KEY`.
- **Agents that are not yet authorized.** Set `KYAOS_HELIX_CONSENT_URL` to the Helix API (for example
  `https://api.helixid.dev`), with `SERVICE_DID`, `SERVICE_SIGNING_KEY` and `KYAOS_CONSENT_USERS` (the demo accounts the
  sample's own login page accepts, `name:password,...`). An agent without the user's consent then gets
  `needs_authorization`, with a link to the sample's own `/consent` page. That page signs the user in and sends them on
  to Helix's consent page. `KYAOS_CONSENT_WINDOW_SECONDS` (default 86400) is the longest a user may allow, and
  `KYAOS_RESUME_TTL_SECONDS` (default 600) the resume token's lifetime. To send users to a consent page of your own,
  set `KYAOS_AUTHORIZATION_URL` instead (not both); retries are then refused outside demo mode until you wire in a
  verifier. See [Agents that are not yet authorized](../integrations/mcp.md#agents-that-are-not-yet-authorized).
- **A real OAuth server.** Drop demo mode and set `OAUTH_ISSUER`. The issuer URL is enough: its keys are read
  from its metadata, and access tokens must be JWTs whose audience is the server's MCP URL (`MCP_RESOURCE`, default
  `http://localhost:3700/mcp`). For an OAuth server that issues opaque tokens, add `OAUTH_CLIENT_ID` and
  `OAUTH_CLIENT_SECRET` and tokens are checked by RFC 7662 introspection. `OAUTH_JWKS_URI` and
  `OAUTH_INTROSPECTION_URL` give the endpoints explicitly and skip discovery.
- **Several identity providers.** Set `OAUTH_ISSUERS` to a JSON array of trusted tenants: provider presets (`entra`,
  `auth0`, `okta`, `keycloak`) or plain `{ "issuer": ... }` entries. Tokens are routed to their issuer by `iss`; an
  issuer not in the list is refused.
- **HelixID OAuth, your own keys, verified-only tools.** `HELIX_OAUTH_URL` accepts tokens from HelixID's authorization
  server (no default: point it at your Helix API) and names it in the metadata, so MCP clients with no SDK sign in
  there; `HELIX_OAUTH_LOGIN_USERS` (demo accounts, with `SERVICE_DID` and `SERVICE_SIGNING_KEY`) turns on the sample's
  own `/oauth/login` page. `LEGACY_API_KEYS` accepts the service's own keys (a JSON object, key to
  `{ principal, scopes? }`, in `x-api-key` or `LEGACY_API_KEY_HEADER`). `CREDENTIALS_REQUIRED_TOOLS=refund_order`
  keeps a tool for verified agents; others get a 401 with `UPGRADE_MESSAGE`. See [MCP Access](../concepts/mcp-access.md).
- **Your own server.** [MCP Integration](../integrations/mcp.md) explains how the sample is wired and how to do the same.
