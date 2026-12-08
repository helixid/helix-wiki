---
id: mcp
title: "@helixid/mcp-middleware"
sidebar_label: "@helixid/mcp-middleware"
sidebar_position: 3
description: Reference for @helixid/mcp-middleware — the one-line MCP gate, the in-process verifier, OAuth validation and RFC 9728 helpers.
---

# `@helixid/mcp-middleware`

The gate for **Model Context Protocol** servers. It verifies HelixID agents' request proofs in the service's own process, accepts OAuth 2.1 bearer tokens on the same server, enforces per-tool scopes and sends audit. For how the pieces fit together, see [MCP Integration](../integrations/mcp.md).

```bash
npm install @helixid/mcp-middleware @helixid/sdk-js
```

`@modelcontextprotocol/sdk` is an **optional peer dependency**: the middleware works on plain request objects and never imports it. This page describes `@helixid/mcp-middleware` 1.0.0. The Python counterpart is `helix_mcp_middleware`, with the same names in snake case: see [Python SDK](./sdk-py.md#helix_mcp_middleware).

## `helixMcpGate` — the one-line gate

For an MCP server over Streamable HTTP, the whole HTTP side of the check is one middleware, for Express, Connect or `node:http`:

```typescript
import { helixMcpGate } from '@helixid/mcp-middleware';

app.use(helixMcpGate({
  resource: 'https://orders.example.com/mcp',
  verifier: { serviceDid: 'did:web:orders.example.com' },
  toolScopes: {
    lookup_order: ['orders:read'],
    refund_order: ['orders:admin'],
  },
}));
// node:http: createServer((req, res) => gate(req, res, () => handleMcp(req, res)))
```

What the gate does:

- serves the RFC 9728 metadata at `/.well-known/oauth-protected-resource<path>`;
- reads each POST to the MCP path and passes every JSON-RPC request through the check;
- lets the open methods through (`initialize`, `notifications/initialized`, `tools/list`), and requires a verified caller for every other;
- answers a refusal with 401 / 403 / 400 and `WWW-Authenticate`;
- answers an agent that has no grant for a tool with `needs_authorization`, when that is configured;
- sends audit by itself;
- passes every other path to `next()`.

The verifier runs in the service's own process. It resolves the agent's DID document and Entity Card, and checks the request proof, the attestations, the grant and revocation status locally. The HelixID API is not asked per call.

### Options

| Option | Purpose |
| --- | --- |
| `resource` | This server's MCP endpoint URL, for example `https://orders.example.com/mcp`. Its path is gated, and the RFC 9728 metadata is served for it. Required. |
| `verifier` | How agents' request proofs are verified: the verifier's settings, or a verifier built with `createLocalVerifier()`. Not needed for an OAuth-only server. |
| `toolScopes` | `Record<toolName, scopes[]>`. Deny by default: an unlisted tool is refused; a listed tool needs every scope in its list (`[]` = any verified caller). |
| `tools` | Per-tool settings. `{ refund_order: { requireDelegation: true } }` makes that tool need a grant: an agent's own attestations are not enough. |
| `needsAuthorization` | Answers a call whose grant is missing or does not cover the tool with `needs_authorization` and a consent link, and verifies the retry that carries the resume token. Built with `createNeedsAuthorization()`. |
| `oauth` | Accept bearer access tokens from one trusted authorization server, or an array of them (see `OAuthIssuerOptions`). |
| `validateOAuthToken` | `(token) => Promise<AuthResult>`: your own bearer validation, for credentials no standard describes. Use this **or** `oauth`, not both. |
| `authorizationServers`, `resourceName`, `scopesSupported` | Fields of the RFC 9728 metadata. |

The full option list is in the [package README](https://github.com/helixid/helix-sdk-js/tree/main/mcp-middleware).

### The verifier's settings

| Setting | Default | Purpose |
| --- | --- | --- |
| `serviceDid` | required | This service's DID. A request proof must name it as its audience, and a grant must name it as its target. |
| `trustedIssuers` | `'*'` | Which attestation issuers are accepted. `'*'` accepts any; a list accepts those DIDs only. |
| `allowOwnAuthority` | `true` | Whether an agent may call on its own attestations, with no grant. A tool that needs the user's consent sets `requireDelegation` instead of turning this off. |
| `nonceStore` | in memory | Where seen nonces are kept. Share one store across instances of the service. |

A service does not have to bind the HelixID issuer to its status list to accept agents hosted by HelixID. An agent's identity credential is issued by its account's DID, and the verifier accepts the status list behind the agent's card when it is signed by that account.

### Audit

The gate sends audit by itself. There is no audit set-up step. It needs `HELIX_API_KEY` in the service's environment: an API key for this service, which can only write audit for this service.

It sends to `https://api.helixid.dev`, and also to `HELIX_API_URL` when that is set to a different address, such as a self-hosted HelixID server. A failed audit write logs a warning and the tool call still runs. At startup the gate prints `HelixID: audit OK`, or the exact reason it is not.

## Other exports

| Export | Purpose |
| --- | --- |
| `helixidMCPMiddleware(options)` | The same check without the HTTP layer, for hosts that wire it in themselves: authenticates the caller, authorizes the tool, and resolves — or throws. |
| `createLocalVerifier(options)` | Builds the in-process verifier, to share between gates. |
| `createNeedsAuthorization(options)` | Builds the `needsAuthorization` option. |
| `createOAuthValidator(options)` | The validator behind the `oauth` option: one trusted issuer or several, JWTs routed by `iss`, opaque tokens sent to the one issuer configured for introspection. Discovers endpoints the entry leaves out. |
| `createJwtValidator(options)` | One issuer, JWT access tokens checked against its JWKS. Needs `jwksUri`. |
| `createIntrospectionValidator(options)` | One issuer, tokens checked by RFC 7662 introspection. Needs `introspection.endpoint`. |
| `entra(options)`, `auth0(options)`, `okta(options)`, `keycloak(options)` | Provider presets: each returns an `oauth` issuer entry. See [Provider presets](#provider-presets). |
| `protectedResourceMetadataUrl(resource)` | The RFC 9728 metadata URL for a resource: `https://host/.well-known/oauth-protected-resource/<path>`. |
| `buildProtectedResourceMetadata(input)` | The RFC 9728 metadata document to serve at that URL. |
| `toHttpErrorResponse(error, { resourceMetadataUrl })` | Maps a middleware error to `{ status, headers: { 'WWW-Authenticate' }, body }`, or `undefined` if the error is not about the caller's credentials. |
| `ProofError` | Error class for `PROOF_MISSING` and `PROOF_INVALID`. Its `reasons` are the verifier's reason codes. |
| `MCPAuthError` | Error class for `CREDENTIAL_CONFLICT`, `OAUTH_TOKEN_INVALID`, `TOOL_NOT_PERMITTED`. |
| `ToolScopeError` | The `INSUFFICIENT_SCOPE` error. Adds `requiredScope` (the first scope the caller lacked) and `requiredScopes` (everything the tool requires). |
| `AuthorizationServerUnavailableError` | The authorization server could not be reached or gave an unusable answer (metadata, JWKS or introspection). Not a bad credential: answer 5xx, never 401. |

## Where credentials are read

| Where | Credential |
| --- | --- |
| The MCP request's `params._meta` (any transport, including stdio) | A HelixID agent's request proof, and its grant when it carries one |
| `Authorization: Bearer <token>` | OAuth access token |

Tool arguments are never read for credentials. The agent side is `kyaos.withRequestProof()` in [`@helixid/sdk-js`](./sdk-js.md#the-request-proof).

## `AuthResult`

What an OAuth validator resolves to.

| Field | Purpose |
| --- | --- |
| `sub` | The token's subject. Required; recorded as `oauthSubject` in audit events. |
| `scopes` | Granted scopes, compared with the tool's required scopes. |
| `clientId` | The OAuth client, if known. |
| `claims` | The full claim set, if you want it. |

## `OAuthIssuerOptions`

One trusted authorization server. The `oauth` option takes one of these or an array (`OAuthOptions`).

| Option | Default | Purpose |
| --- | --- | --- |
| `issuer` | required | Expected `iss`. Must match the token's claim exactly, including any trailing slash. |
| `audience` | required | Expected `aud` (string or list): this server's resource identifier. |
| `jwksUri` | from metadata | The authorization server's `jwks_uri`. Must be `https`, except on a loopback host. |
| `introspection` | none | `{ clientId, clientSecret, endpoint?, cacheTtlMs?, allowMissingAudience? }`: check tokens by RFC 7662 introspection. See below. |
| `introspectJwts` | `false` | With both `jwksUri` and `introspection`: after a JWT's signature and claims check out, also introspect it, so a token revoked at the authorization server is refused before it expires. |
| `scopeClaims` | `['scope', 'scp']` | The claims that carry granted scopes. All listed are merged; each may be a space-separated string or an array. |
| `requireAccessTokenType` | `false` | Require the JWT header `typ` to be `at+jwt` (RFC 9068), so an ID token with a matching audience is not accepted as an access token. |
| `algorithms` | RS/PS/ES 256–512, EdDSA | Allowed signing algorithms. `none` and `HS*` are never accepted. |
| `clockToleranceSeconds` | `30` | Allowed skew for `exp` and `nbf`. |
| `jwksCacheTtlMs` | 10 minutes | How long fetched keys are trusted. |
| `jwksRefetchCooldownMs` | 30 seconds | Minimum gap between refetches triggered by an unknown `kid` (key rotation). |

`OAuthJwtOptions` is this shape with `jwksUri` required: the original `oauth` form, still accepted.

**`{ issuer, audience }` is enough.** What the entry asks for decides how tokens are checked:

- `jwksUri`, or nothing at all: JWTs are verified against the issuer's keys.
- `introspection`: tokens are introspected. With `jwksUri` as well, JWTs are still verified by keys alone unless `introspectJwts` is set.

A URL the entry leaves out (`jwks_uri`, or `introspection_endpoint` when `introspection` has no `endpoint`) is read from the issuer's metadata: `<issuer>/.well-known/openid-configuration` or the RFC 8414 `oauth-authorization-server` document. It is fetched on first use, kept, and retried on the next token if the lookup failed. The issuer must then be `https` (or loopback).

**Several issuers.** A JWT is routed to its issuer by its `iss` claim, before verification, and that issuer's validator re-checks `iss` on the verified claims. An issuer not in the list is refused before any request is sent to an authorization server. A token that is not a JWT is opaque and names no issuer, so it goes to the one issuer configured for introspection. Only one issuer may have `introspection`; construction throws otherwise, as it does for an empty list or an issuer listed twice.

JWT validation checks the signature, `iss`, `aud`, `exp` (required), `nbf` (if present) and `sub` (required). The client is read from `client_id` or `azp`. Tokens with a `crit` header are rejected.

### `OAuthIntrospectionOptions`

| Option | Default | Purpose |
| --- | --- | --- |
| `clientId`, `clientSecret` | required | This server's own client credentials at the authorization server, sent as HTTP Basic. |
| `endpoint` | from metadata | The `introspection_endpoint`. Must be `https`, except on a loopback host. `createIntrospectionValidator` needs it given; `createOAuthValidator` can discover it. |
| `cacheTtlMs` | 60 seconds | How long a positive answer is reused, never past the token's `exp`. `0` disables the cache. "Not active" answers and failures are not cached. |
| `allowMissingAudience` | `false` | Accept an active token whose introspection response has no `aud`. Off by default: without an audience there is no proof the token was issued for this server. |

An introspected token must be reported `active`, must not be reported as another token type (`token_type` other than `bearer` or `access_token`), and passes the same issuer, audience, expiry and not-before checks. Its subject is `sub`, or `client_id` when there is no `sub`.

Introspection needs this server's own client at the authorization server, so it fits a tenant you run. Tokens from another organisation's tenant can only be verified by public keys, as JWTs.

### Provider presets

There is no provider-wide default: every customer of Auth0, Okta, Entra or Keycloak has their own authorization server, and trusting "Auth0" would accept tokens issued in anyone's tenant. A preset takes the values that name **your** tenant and fills in that provider's exact issuer string and endpoints.

| Preset | You give | Tokens | Notes |
| --- | --- | --- | --- |
| `entra` | `tenantId`, `audience` | JWT | v2.0 access tokens. `tenantId` must be the directory ID (a GUID), not `common`. `audience` is the API's application ID. Scopes are read from `scp` and `roles`. |
| `auth0` | `domain`, `audience` | JWT | The issuer ends with a slash. Clients must request the API audience, or Auth0 issues an opaque token this server cannot check. |
| `okta` | `domain`, `audience`, `authorizationServerId?`, `introspection?`, `introspectJwts?` | JWT, opaque | A custom authorization server (`default` unless named), not the org authorization server. |
| `keycloak` | `baseUrl`, `realm`, `audience`, `introspection?`, `introspectJwts?` | JWT, opaque | Add an audience mapper to the realm's client so `aud` names this server. |

For `okta` and `keycloak`, `introspection` is `{ clientId, clientSecret }` plus the optional cache settings; the preset supplies the endpoint.

```typescript
import { helixidMCPMiddleware, entra, okta } from '@helixid/mcp-middleware';

const requireHelix = helixidMCPMiddleware({
  toolScopes: { lookup_order: ['orders:read'] },
  oauth: [
    entra({ tenantId: '<directory id>', audience: '<API application id>' }),
    okta({ domain: 'dev-1.okta.com', audience: resource, introspection: { clientId: '...', clientSecret: '...' } }),
    { issuer: 'https://as.example.com', audience: resource },
  ],
});
```

## Errors

| `code` | Thrown when | `toHttpErrorResponse` |
| --- | --- | --- |
| `PROOF_MISSING` | No credential anywhere. | 401, challenges without an error code |
| `PROOF_INVALID` | The verifier refused the request proof: a bad signature, another audience, another body, a replayed nonce, a revoked credential. | 401 `invalid_token` |
| `OAUTH_TOKEN_INVALID` | A bearer token failed validation, or bearer tokens are not configured. | 401 `invalid_token` |
| `CREDENTIAL_CONFLICT` | Two `Authorization` headers. | 400 `invalid_request` |
| `INSUFFICIENT_SCOPE` | The caller lacks a required scope (`ToolScopeError`). | 403 `insufficient_scope`, with `scope="…"` |
| `TOOL_NOT_PERMITTED` | `toolScopes` is set and the tool is not in it. | 403 `insufficient_scope` |

Every mapped response carries two challenges in one `WWW-Authenticate` header, `Bearer …` and `KyaOS …`, each with
`resource_metadata`. On a missing scope, each challenge also carries `scope="…"` listing every scope the tool requires
(RFC 6750), so a client can ask its authorization server for them and retry once.

An agent that has a DID but no grant for the tool is not answered with a plain refusal when `needsAuthorization` is
set: it gets `needs_authorization` with a consent link and a resume token.

Other errors map to `undefined`: handle them as server errors. That includes `AuthorizationServerUnavailableError`,
thrown when the authorization server's metadata, JWKS or introspection endpoint cannot be reached or returns something
unusable. The caller's token was not shown to be bad, so answer 5xx, never 401.

## Removed since earlier releases

| Removed | Use instead |
| --- | --- |
| `attachHelixVP()`, `AttachHelixVPOptions` | `kyaos.withRequestProof()` in `@helixid/sdk-js`. There are no Verifiable Presentations. |
| `Authorization: HelixVP`, the `X-Helix-VP` header, `_meta["x-helix-vp"]` | The request proof in the MCP request's `_meta`. |
| The `client` and `allowSelfSigned` options | `verifier`. Verification runs in-process; no `HelixClient` is needed. |
| `createHelixAuditSink()`, `createHelixAuditReporter()` | Nothing. The gate sends audit by itself. |
