---
id: mcp
title: "@helixid/mcp-middleware"
sidebar_label: "@helixid/mcp-middleware"
sidebar_position: 3
description: Reference for @helixid/mcp-middleware — the one-line MCP gate, the in-process verifier, HelixID OAuth, legacy keys and credentials-required tools, needs_authorization and consent, response proofs, audit, stores, OAuth validation and RFC 9728 helpers.
---

# `@helixid/mcp-middleware`

The gate for **Model Context Protocol** servers. It verifies HelixID agents' request proofs in the service's own process, accepts OAuth 2.1 bearer tokens (from HelixID's own authorization server or any other) and the service's existing API keys on the same server, hands every caller over as one principal, enforces per-tool scopes, keeps chosen tools for verified agents, and sends audit. For how the pieces fit together, see [MCP Integration](../integrations/mcp.md) and [MCP Access](../concepts/mcp-access.md).

```bash
npm install @helixid/mcp-middleware @helixid/sdk-js
```

`@modelcontextprotocol/sdk` is an **optional peer dependency**: the middleware works on plain request objects and never imports it. `ioredis` and `@aws-sdk/client-dynamodb` with `@aws-sdk/lib-dynamodb` are optional too, loaded only when a Redis or DynamoDB store is chosen. This page describes `@helixid/mcp-middleware` 4.0.0. The Python counterpart is `helix_mcp_middleware`, with the same names in snake case: see [Python SDK](./sdk-py.md#helix_mcp_middleware).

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

- serves the RFC 9728 metadata at `/.well-known/oauth-protected-resource<path>`, and `/.well-known/mcp` whenever it knows its DID;
- reads each POST to the MCP path and passes every JSON-RPC request through the check; other methods on that path get 405, a body over `maxBodyBytes` gets 413;
- lets the open methods through (`initialize`, `notifications/initialized`, `tools/list`), and requires a verified caller for every other;
- answers a refusal with 401 / 403 / 400 and `WWW-Authenticate`, and 503 with `Retry-After: 5` when an OAuth server is down;
- answers an agent that has no service visa (a grant, `DelegationCredential`) for a tool with `needs_authorization`, when that is configured;
- signs its answers, when the KYA-OS runtime (`kyaos`) is set;
- sends audit by itself;
- passes every other path to `next()`.

The handler gets `req.helixMcp`: `body`, `call`, `callers`, `authenticatedAgentDid`, `wrapTool(name, handler)` (signs the tool's result when `kyaos` is set) and `handshake(args)`.

The verifier runs in the service's own process. It resolves the agent's DID document and Entity Card, and checks the request proof, the base visas (capability attestations, `CapabilityAttestationCredential`), the service visas and revocation status locally. The HelixID API is not asked per call: calls verify with HelixID unreachable. HelixID is contacted only for audit, for consent (`createServiceLoginConsent`) and by the optional revocation-signal client.

### Options

| Option | Default | Purpose |
| --- | --- | --- |
| `resource` | required | This server's MCP endpoint URL, for example `https://orders.example.com/mcp`. Its path is gated, and the RFC 9728 metadata is served for it. |
| `verifier` | none | How agents' request proofs are verified: the verifier's settings (`serviceDid` defaults to the gate's), or a verifier built with `createLocalVerifier()`. Not needed for an OAuth-only server. |
| `serviceDid` | none | This service's DID: the audience of every proof. `expectedTargetService` is its older name. |
| `toolScopes` | unset | `Record<toolName, scopes[]>`. Once set, deny by default: an unlisted tool is refused with `TOOL_NOT_PERMITTED`; a listed tool needs every scope in its list (`[]` = any verified caller). |
| `requiredScopes` | none | Scopes for every tool when `toolScopes` is unset. |
| `openMethods` | `initialize`, `notifications/initialized`, `tools/list` | Methods that need no credential. `[]` opens nothing. |
| `resourceScopes`, `promptScopes` | deny by default | Scopes for `resources/read`, `resources/subscribe`, `resources/unsubscribe` (by URI) and `prompts/get`. |
| `minimumLevel` | `'L3'` | The lowest Card level (`L1`, `L2`, `L3`) a KYA-OS call must reach. OAuth and legacy callers are not level-checked. |
| `tools` | none | Per-tool settings: `minimumLevel`; `requireDelegation: true`, which makes that tool need a service visa: an agent's own base visas are not enough; and `credentialsRequired` (`true` keeps the tool for verified agents, `false` exempts it from the global setting). |
| `l3MinusSatisfiesL3` | `true` | Whether an `L3-minus` call (a proof with no OAuth token to bind to) meets an `L3` minimum. |
| `needsAuthorization` | none (plain 403) | Answers a call whose service visa is missing or does not cover the tool with `needs_authorization` and a consent link, and verifies the retry that carries the resume token. Built with `createNeedsAuthorization()`. |
| `oauth` | none | Accept bearer access tokens from one trusted OAuth server, or an array of them (see `OAuthIssuerOptions`). |
| `validateOAuthToken` | none | `(token) => Promise<AuthResult>`: your own bearer validation, for credentials no standard describes. Use this **or** `oauth`, not both. |
| `legacy` | none | `{ validate, headers?, defaultScopes? }`: your own API keys or tokens, accepted while clients move over. See [Your own keys](#your-own-keys-legacy). |
| `credentialsRequired` | `false` | `true` keeps every gated method for verified agents (KYA-OS or HelixID OAuth). Per tool: `tools[name].credentialsRequired`. |
| `upgrade` | `DEFAULT_UPGRADE_MESSAGE` | `{ message?, url? }`: what a refused legacy or third-party OAuth caller is told. |
| `audit` | built in | Left out, the gate builds its own audit with `HELIX_API_KEY` (see [Audit](#audit)). Settings (`{ includeToolNames, delivery, outboxDir, startupCheck }`), an `McpAuditTrail` of your own, or `false`. |
| `kyaos` | none | The KYA-OS runtime from `createKyaOs()`: the handshake tool, sessions, and signed answers. |
| `wellKnown` | on when the DID is known | `/.well-known/mcp`. `false` turns it off; an object sets the document's other members. |
| `inboundDelegation` | on with a verifier | Accepts calls another service forwards with the `KYA-OS-Delegation-*` headers. `false` turns it off. |
| `env` | `process.env` | Where `KYAOS_NONCE_STORE` and the audit variables are read. |
| `maxBodyBytes` | 1,000,000 | Larger bodies get 413. |
| `trustProxy` | `false` | Take the client IP from the first `X-Forwarded-For` entry (for audit only). |
| `onServerError` | none | Called for 500 and 503 faults. |
| `authorizationServers`, `resourceName`, `scopesSupported` | `authorizationServers`: the issuer of each `helixOAuth()` entry; `scopesSupported`: every scope in `toolScopes`, `resourceScopes` and `promptScopes` | Fields of the RFC 9728 metadata. |

The gate object also exposes `guard`, `metadata`, `metadataUrl`, `mcpPath`, `wellKnown` (the document), `audit` and `auditReady` (a promise of the startup checks).

The full option list is in the [package README](https://github.com/helixid/helix-sdk-js/tree/main/mcp-middleware).

### The verifier's settings: `createLocalVerifier`

The same settings go in the gate's `verifier` option or in `createLocalVerifier(options)`.

| Setting | Default | Purpose |
| --- | --- | --- |
| `serviceDid` | required | This service's DID (must start with `did:`). A request proof must name it as its audience, and a service visa must name it as its target. |
| `resource` | `serviceDid` | The chain's expected `invocationTarget`. |
| `resourceOwner`, `trustedRootIssuers` | none | Pin who may start a chain. |
| `trustedIssuers` | `'*'` | Which issuers of base visas are accepted. `'*'` accepts any; a list accepts those DIDs only. |
| `allowOwnAuthority` | `true` | Whether an agent may call on its own base visas, with no service visa: it gets the scopes of its base visas that the service offers, when its card names no `responsibleParty`. A tool that needs the user's consent sets `requireDelegation` instead of turning this off. |
| `requireLinkOrigin` | `true` | Every service visa in a chain must carry `onBehalfOf` and `issuerType`. `false` reads chains made before this was required. |
| `catalog` | the leaf's scopes (the gate passes its `toolScopes`) | The scopes the service offers. |
| `maxChainLength` | 10 | Longest chain accepted. |
| `skewSeconds` | 5 | Clock skew allowed on a proof's window. |
| `maxClockSkewMs` | 120,000 | Clock skew allowed on credentials (at most 600,000). |
| `nonceStore` | in memory | Where seen nonces are kept. Share one store across instances of the service. In the gate's settings form, the default is the store `KYAOS_NONCE_STORE` names; a pre-built verifier keeps its own. |
| `fetch` | `createResolutionFetch()` | How DID documents, cards and status lists are fetched: https only, public addresses only, same-origin redirects, 5 s timeout, 1 MiB. |
| `allowLoopbackHttp` | `false` | Allow `http://localhost` for development. |
| `resolveDid`, `resolveDidKeys`, `resolveCard`, `fetchStatusList`, `checkRevocation` | built in | Seams. `resolveCard` reads the `KyaOsEntityCard` service of the agent's DID document. |
| `statusCache` | in memory, 300 s TTL | Status list cache. Share it across instances with `RedisStatusCacheStore`. |
| `rotationSequenceStore` | in memory | Key-rotation guard. `RedisRotationSequenceStore` for several instances. |
| `cards`, `statusListIssuers` | none | Cards by agent DID from configuration (read first); pinned status-list keepers. |
| `reportVerification`, `onReportError`, `clock`, `log` | — | The gate records each verification in its audit event. |

These defaults are the gate's. The core verifier in `@helixid/sdk-js` (`kyaos.verifier.verify`) defaults `allowOwnAuthority` and `requireLinkOrigin` to `false`.

A service does not have to bind the HelixID issuer to its status list to accept agents hosted by HelixID. The verifier reads the status list behind an agent's card as kept by the `controller` named in the agent's DID document (its account), or by the agent's own DID when the document names none.

A cached status read is not fresh, which lowers a call from `L3` to `L2`. Tools that need `L3` (the default) therefore read status lists live, past the cache.

## HelixID OAuth, your own keys and credentials required

Beside KYA-OS request proofs, the gate takes access tokens from HelixID's authorization server, from third-party
authorization servers, and the service's own keys, and hands every identified caller to the tool as a `HelixPrincipal`
on `caller.principal` (also `principalOf(caller)`). The model is in [MCP Access](../concepts/mcp-access.md).

| `authMethod` | How the caller got in | `verifiedAgent` | `id` | Recorded as |
| --- | --- | --- | --- | --- |
| `kyaos` | KYA-OS request proof / delegation chain | yes | the agent DID | its DID; `proof.verified`, source `delegation` |
| `helix-oauth` | access token from HelixID's authorization server (`helixOAuth()`) | yes | the agent DID (`act.sub`) | the Helix-held agent DID; source `grant`, `grantRef` = the consent grant |
| `oauth` | access token from a third-party authorization server | no | `oauth:<iss>#<sub>` | keyed commitment of `sub`; source `policy` |
| `legacy` | the service's own key (`legacy.validate`) | no | `legacy:<principalId>` | keyed commitment of the key's owner; source `policy` |

`HelixPrincipal` also carries `scopes`, and where they apply `agentDid`, `subject`, `issuer`, `clientId`,
`credentialId` (the grant or the chain's root credential), `level`, `proofAssurance` and `legacy` (`{ principalId, label? }`).
`VERIFIED_AUTH_METHODS` is `['kyaos', 'helix-oauth']`. Every decision about an identified caller is audited with
`authorization.verificationCode: auth:<method>` (`authVerificationCode()`).

### HelixID OAuth

Register the MCP server at your Helix API as an OAuth resource, with your own login page as its `loginUrl`
([HTTP API](./http-api.md#oauth-authorization-server-for-mcp-clients)), then:

```typescript
import { helixMcpGate, helixOAuth, createHelixOAuthLogin } from '@helixid/mcp-middleware';

const resource = 'https://orders.example.com/mcp';
app.use(helixMcpGate({ resource, toolScopes, oauth: helixOAuth({ helixUrl: HELIX_API_URL, resource }) }));
// The RFC 9728 metadata now names HELIX_API_URL as the authorization server, unless authorizationServers is set.

// The login page: Helix sends the browser to loginUrl?helix_authorization=<id> (HELIX_AUTHORIZATION_PARAM).
const login = createHelixOAuthLogin({ helixUrl: HELIX_API_URL, serviceDid, signer });
app.get('/oauth/login', requireYourOwnLogin, async (req, res) => {
  const authorizationId = login.authorizationIdOf(req.url);
  const { url } = await login.complete(authorizationId, req.user.id); // signs the login assertion with the service's key
  res.redirect(303, url);                                            // Helix asks the user's consent, then returns a code
});
```

`helixOAuth({ helixUrl, resource, introspection?, introspectJwts? })` is an `oauth` entry: issuer `helixUrl`, audience
`resource`, keys from `<helixUrl>/oauth/jwks.json`, `EdDSA` only, `typ: at+jwt` required, scopes from `scope`.
`createHelixOAuthLogin({ helixUrl, serviceDid, signer, ttlSeconds? })` returns `authorizationIdOf(url | URL | URLSearchParams)`
and `complete(authorizationId, serviceUserId)`, which resolves to `{ url }`. The assertion lives at most 120 s and
names the user by your own id (at most 256 characters); tokens carry only a hash of it, as `sub`. `helixUrl` has no default, so
nothing is sent to `api.helixid.dev` unless you name it. `kyaos.consent.signOAuthLoginAssertion()` in
[`@helixid/sdk-js`](./sdk-js.md) signs the assertion alone, for a login page built another way.

A HelixID OAuth caller is a verified agent but is not level-checked. Missing a scope, it gets the ordinary
`insufficient_scope` 403 naming the scope (the client asks for it at the next sign-in), never `needs_authorization`.

### Your own keys (legacy)

```typescript
helixMcpGate({
  resource, toolScopes,
  legacy: {
    headers: ['x-api-key'],                          // default ['authorization']
    validate: async ({ header, scheme, value }) => { // undefined: not one of yours
      const key = await keys.find(value);
      return key && { principalId: key.accountId, scopes: key.scopes, label: key.name };
    },
  },
});
```

A bearer JWT from a configured `oauth` issuer always goes to OAuth; any other `Authorization` value goes to `validate`
first, and an unknown bearer then goes on to OAuth when one is configured. A key `validate` does not know is
`LEGACY_KEY_INVALID` (401 `invalid_token`). A key in another header next to another credential is
`CREDENTIAL_CONFLICT`. A `validate` that throws is a server fault (500), not a refusal. `defaultScopes` applies to a
key whose principal names no scopes.

### Credentials required

`credentialsRequired: true` keeps every gated method for verified agents; `tools: { refund_order: { credentialsRequired: true } }`
keeps one tool (`false` exempts one from the global setting). It is checked after the scopes and before the Card level.
A `legacy` or `oauth` caller gets `CredentialsRequiredError` (`CREDENTIALS_REQUIRED`), which `toHttpErrorResponse`
answers with 401 `insufficient_user_authentication` and an `upgrade` member:

```json
{ "error": "insufficient_user_authentication", "error_description": "<upgrade message>",
  "upgrade": { "message": "<upgrade message>", "url": "<upgrade.url>", "authorization_servers": ["<HELIX_API_URL>"] } }
```

The refusal is audited as `authorization.denied` with reason `credentials_required` (`CREDENTIALS_REQUIRED_REASON`).
`credentialsRequiredFor(options, toolName)` says whether a tool needs a verified agent. A bad `upgrade` setting throws
when the gate is built.

## `needs_authorization` and consent

An agent with a passport (its DID) and a valid proof, but no service visa that covers the tool, is not refused with a plain 403 when `needsAuthorization` is set. It gets a challenge:

```json
{ "error": "needs_authorization", "message": "…", "authorizationUrl": "…", "resumeToken": "…",
  "expiresAt": 1765190000, "scopes": ["orders:admin"], "display": {}, "helixConsent": { "helixUrl": "…", "ref": "…" } }
```

- With `kyaos` set, the challenge is the call's tool result: HTTP 200, `isError: true`, the challenge in `structuredContent`, and a response proof with outcome `needs_authorization` over the whole result, so `authorizationUrl` is signed.
- Without `kyaos`, it is HTTP 403 with `error="needs_authorization"` and the challenge as the body, unsigned.

A 401 is only for a caller with no credential (`PROOF_MISSING`) or an invalid proof. A challenge is sent only when the caller is identified and the call names a tool. Each challenge is audited as a denial with reason `needs_authorization`.

The **resume token** is single use, bound to the agent, the tool and the scopes, and lives 600 s by default. The retry carries it as the `_kyaos_resume` argument and the new service visa as `_kyaos_delegation`; both are stripped before the tool runs. A refused retry is `ResumeRefusedError` (`RESUME_REFUSED`, 403) with a reason: `resume_token_malformed`, `resume_token_unknown`, `resume_token_agent_mismatch`, `resume_token_tool_mismatch`, `resume_token_scope_mismatch`, `delegation_missing`, `delegation_refused`, `retry_authorizer_missing`. Completing consent never authorizes a call by itself.

Consent starts at the service: the link points at the service's own login page, the service signs its user in, and only then sends them to Helix's consent page with a pass it signed. Helix runs no end-user login.

```typescript
import { createLocalVerifier, createNeedsAuthorization, createServiceLoginConsent, consentRetryAuthorizer, helixMcpGate } from '@helixid/mcp-middleware';

const verifier = createLocalVerifier({ serviceDid });
const consent = createServiceLoginConsent({
  helixUrl: 'https://api.helixid.dev',
  serviceDid,
  signer,                      // the service's own signer; its DID must be serviceDid
  windowSeconds: 30 * 86_400,  // the longest the user may allow
  loginUrl: 'https://orders.example.com/consent',
});

app.use(helixMcpGate({
  resource, verifier, toolScopes,
  tools: { refund_order: { requireDelegation: true } },
  needsAuthorization: createNeedsAuthorization({
    authorizationUrl: consent.authorizationUrl,
    authorizer: consentRetryAuthorizer(verifier),
  }),
}));

// On the service's /consent page, after it has signed the user in:
const { url } = await consent.start(String(req.query.start), userId)
res.redirect(url ?? "/consent/done") // Helix's consent page, or straight back when a live grant already covers it
```

| `createNeedsAuthorization` option | Default |
| --- | --- |
| `authorizationUrl` | Required. A URL, or a function of the challenge returning a URL or `{ url, helixConsent }`. |
| `authorizer` | Refuses every retry. Use `consentRetryAuthorizer(verifier)`, which verifies the service visa with live status reads and checks it was given to the token's agent. |
| `store` | The store `KYAOS_NONCE_STORE` names (see [Stores](#stores)). Await `ready()` at startup with Redis. |
| `ttlSeconds` | 600. |
| `message`, `display`, `serviceDid`, `auditSink`, `onAuditError`, `env`, `log`, `now` | — |

| `createServiceLoginConsent` option | Default |
| --- | --- |
| `helixUrl`, `serviceDid`, `signer`, `windowSeconds`, `loginUrl` | Required. `serviceDid` must equal `signer.did`. |
| `store` | `MemoryConsentStartStore` (one process). |
| `startTtlSeconds` | 600. |
| `display`, `returnUrl`, `fetch`, `now` | — |

It returns `{ authorizationUrl, start(startId, serviceUserId, { returnUrl? }), withdraw(consentId) }`. `start` throws `ConsentStartUnknownError` for an unknown, used or expired start id. On Helix's page the user picks a duration and can untick requested scopes; Helix signs one service visa with the user's key.

If Helix refuses the consent request because of the agent (for example a scope not on its base visas), the call gets a 403 `INSUFFICIENT_SCOPE`. If Helix's consent service is unreachable, the call gets 503.

## Response proofs and `/.well-known/mcp`

With `kyaos` set (`createKyaOs({ signer })`), the service signs the outcome of every tool call: a detached EdDSA JWS at `result._meta["org.kya-os/response-proof"]`, over `{ did, kid, ts, nonce, audience, sessionId, requestHash, responseHash?, outcome, reason?, clientDid?, prf }`. Outcomes are `allowed` and `needs_authorization` (both with `responseHash`) and `denied`. Allowed results are signed inside `wrapTool`. The agent checks them with `kyaos.verifyResponseProof()` in [`@helixid/sdk-js`](./sdk-js.md), or lets `helixTransport` do it.

`createKyaOs` options: `signer` (required; its DID is the server DID), `publicOrigin`, `clockSkewSeconds` (default 120, 30 to 600), `nonceStore` (default from `KYAOS_NONCE_STORE`), `session` (`{ enabled: true, ttlMinutes: 30, store }`), `toolsEndpoint`, `env`, `log`, `now`. Await `kya.ready()`. It adds the `_kyaos_handshake` tool, open to any agent.

The gate serves `/.well-known/mcp` at the origin of `resource` whenever it knows its DID. Agents read the service DID from it.

| Member | Value |
| --- | --- |
| `version` | `"1.0"` |
| `serverDid` | The service's `did:web` or `did:key`. |
| `endpoints.tools` | The MCP endpoint. `endpoints.handshake` while sessions are on. |
| `clockSkewSeconds` | 120 by default. |
| `capabilities` | `{ proofs, delegation, statusList, crisp }`. `proofs` is true when `kyaos` signs answers. |
| `supportedDidMethods`, `proofAlgorithms` | `did:web`, `did:key`; `EdDSA`. |

The document is checked against the KYA-OS schema at startup (`WellKnownMcpError`, `WELL_KNOWN_MCP_INVALID`) and served with `cache-control: public, max-age=300`. `serveIdentity()` serves the service's own `did.json` and Entity Card.

## Audit

The gate sends audit by itself. There is no audit set-up step. It needs `HELIX_API_KEY` in the service's environment: this service's API key, tied to this service. It is sent as `Authorization: Bearer` to `POST /v1/audit/submissions`.

It sends to `https://api.helixid.dev` (`DEFAULT_HELIX_API_URL` replaces that address for local testing), and also to `HELIX_API_URL` when that is set to a different address, such as a self-hosted HelixID server.

At startup the gate checks the key (`POST /v1/audit/check`) and prints `HelixID: audit OK`, or `HelixID: audit is not working: <reason>`. Without `HELIX_API_KEY` or a service DID, it prints `HelixID: audit is off: <reason>` and runs without audit. The result is on `gate.auditReady`; `startupCheck: false` skips the check.

| `delivery` | Behaviour |
| --- | --- |
| `best-effort` (default) | A failed write logs `HelixID: audit write failed: <reason>` (at most once per 30 s) and the tool call still runs. |
| `required` | Fail closed: the tool does not run without an audit receipt (`audit_delivery_failed`); a failed final write marks the result `_meta["org.kya-os/audit"] = { status: "degraded" }`. |
| `buffered` | Writes go to a durable outbox in `outboxDir` and are delivered in order in the background, across restarts. |

Events never carry tool arguments, results, bearer tokens or credentials. Tool names are left out unless `includeToolNames` is set.

## Stores

The replay (nonce) store and the resume-token store are chosen by environment variables. Several instances of a service must share one.

| Variable | Default | Purpose |
| --- | --- | --- |
| `KYAOS_NONCE_STORE` | `memory` | `memory`, `redis` or `dynamo`. |
| `KYAOS_REDIS_URL` | — | `redis://` or `rediss://`. Required for `redis` (`npm install ioredis`). |
| `KYAOS_NONCE_KEY_PREFIX` | `kyaos:nonce:` | Redis key prefix. |
| `KYAOS_DYNAMO_TABLE` | — | Required for `dynamo` (`npm install @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb`). |
| `KYAOS_DYNAMO_KEY_ATTRIBUTE` | `pk` | |
| `KYAOS_DYNAMO_TTL_ATTRIBUTE` | `expiresAt` | |
| `KYAOS_DYNAMO_REGION`, `KYAOS_DYNAMO_ENDPOINT` | AWS SDK default | AWS credentials come from the AWS SDK chain, never these variables. |
| `KYAOS_RESUME_KEY_PREFIX` | `kyaos:resume:` | Resume tokens follow `KYAOS_NONCE_STORE`. With `dynamo` they stay in memory (there is no DynamoDB resume-token store) and a warning is logged. |

It fails closed: an unknown store or a missing variable throws at startup, a missing package rejects `ready()`, and nothing falls back to memory. A memory store with `NODE_ENV` or `ENV` set to `production` logs a warning. JavaScript and Python instances write the same keys.

The status cache (`RedisStatusCacheStore`), the rotation-sequence store (`RedisRotationSequenceStore`) and the consent start store are passed in code.

## Other exports

| Export | Purpose |
| --- | --- |
| `helixidMCPMiddleware(options)` | The same check without the HTTP layer, for hosts that wire it in themselves: authenticates the caller, authorizes the tool, and resolves — or throws. Also `.authorize(call)` and `.verifier`. `helixMcpGate` uses it inside. |
| `createLocalVerifier(options)` | Builds the in-process verifier, to share between gates. |
| `createNeedsAuthorization(options)`, `createServiceLoginConsent(options)`, `consentRetryAuthorizer(verifier)` | Build the `needsAuthorization` option. |
| `createKyaOs(options)` | The KYA-OS runtime: handshake, sessions, response proofs. |
| `createGateAudit`, `createMcpAuditTrail`, `runAuditedTool`, `auditToolHandlers` | Audit for hosts that do not use the gate's built-in audit. |
| `serveIdentity()`, `createWellKnownMcp()` | Serve the service's DID document, Entity Card and `/.well-known/mcp`. |
| `createRevocationSignalClient()` | Subscribe to Helix's revocation signals (SSE or push), so a revoked credential is dropped from the cache at once. |
| `withDelegation()`, `runWithDelegation()` | Forward a call to another service under the caller's delegation. |
| `createOAuthValidator(options)` | The validator behind the `oauth` option: one trusted issuer or several, JWTs routed by `iss`, opaque tokens sent to the one issuer configured for introspection. Discovers endpoints the entry leaves out. |
| `createJwtValidator(options)` | One issuer, JWT access tokens checked against its JWKS. Needs `jwksUri`. |
| `createIntrospectionValidator(options)` | One issuer, tokens checked by RFC 7662 introspection. Needs `introspection.endpoint`. |
| `entra(options)`, `auth0(options)`, `okta(options)`, `keycloak(options)` | Provider presets: each returns an `oauth` issuer entry. See [Provider presets](#provider-presets). |
| `helixOAuth(options)`, `createHelixOAuthLogin(options)`, `HELIX_AUTHORIZATION_PARAM` | HelixID's own authorization server: the `oauth` entry, and the login page's side. See [HelixID OAuth](#helixid-oauth). |
| `principalOf(caller)`, `HelixPrincipal`, `VERIFIED_AUTH_METHODS` | One shape for every identified caller. |
| `credentialsRequiredFor()`, `DEFAULT_UPGRADE_MESSAGE`, `CREDENTIALS_REQUIRED_REASON`, `CredentialsRequiredError` | Credentials required. |
| `authVerificationCode(method)`, `AUTH_VERIFICATION_PREFIX` | The `auth:<method>` audit code. |
| `protectedResourceMetadataUrl(resource)` | The RFC 9728 metadata URL for a resource: `https://host/.well-known/oauth-protected-resource/<path>`. |
| `buildProtectedResourceMetadata(input)` | The RFC 9728 metadata document to serve at that URL. |
| `toHttpErrorResponse(error, { resourceMetadataUrl })` | Maps a middleware error to `{ status, headers: { 'WWW-Authenticate' }, body }`, or `undefined` if the error is not about the caller's credentials. |
| `ProofError` | Error class for `PROOF_MISSING` and `PROOF_INVALID`. Its `reasons` are the verifier's reason codes. `LevelError` extends it. |
| `MCPAuthError` | Error class for `CREDENTIAL_CONFLICT`, `OAUTH_TOKEN_INVALID`, `LEGACY_KEY_INVALID`, `TOOL_NOT_PERMITTED`, `RESOURCE_NOT_PERMITTED`, `PROMPT_NOT_PERMITTED`. |
| `ToolScopeError` | The `INSUFFICIENT_SCOPE` error. Adds `requiredScope` (the first scope the caller lacked) and `requiredScopes` (everything the tool requires). |
| `AuthorizationServerUnavailableError` | The OAuth server could not be reached or gave an unusable answer (metadata, JWKS or introspection). Not a bad credential: answer 5xx, never 401. |

## Where credentials are read

| Where | Credential |
| --- | --- |
| `params._meta["org.kya-os/request-proof"]` of the MCP request (any transport, including stdio) | A HelixID agent's request proof |
| `params._meta["org.kya-os/delegation-chain"]` | The chain of service visas it acts under, when it acts for someone |
| `Authorization: Bearer <token>` | OAuth access token (or, with `legacy`, one of the service's own keys). Sent with a proof, it is the proof's sender constraint, not a second caller. |
| `legacy.headers` (for example `x-api-key`) | The service's own key, with the `legacy` option |
| `KYA-OS-Delegation-*` headers | A call another service forwards (with `inboundDelegation`) |

Tool arguments are never read for credentials, except `_kyaos_resume` and `_kyaos_delegation` on a `needs_authorization` retry. `X-Helix-VP` and `_meta["x-helix-vp"]` are not read. The agent side is `kyaos.withRequestProof()` in [`@helixid/sdk-js`](./sdk-js.md#the-request-proof).

## `AuthResult`

What an OAuth validator resolves to.

| Field | Purpose |
| --- | --- |
| `sub` | The token's subject. Required; recorded as `oauthSubject` in audit events. |
| `scopes` | Granted scopes, compared with the tool's required scopes. |
| `clientId` | The OAuth client, if known. |
| `claims` | The full claim set, if you want it. |
| `issuer` | The issuer that vouched for the token. |
| `authMethod` | `'helix-oauth'` for a HelixID token (set by `helixOAuth()`), else `'oauth'`. |
| `actor` | HelixID tokens: the agent DID the token acts for (`act.sub`). |
| `credentialId` | HelixID tokens: the grant the token rests on (`helix_grant`). |

## `OAuthIssuerOptions`

One trusted OAuth server. The `oauth` option takes one of these or an array (`OAuthOptions`).

| Option | Default | Purpose |
| --- | --- | --- |
| `issuer` | required | Expected `iss`. Must match the token's claim exactly, including any trailing slash. |
| `audience` | required | Expected `aud` (string or list): this server's resource identifier. |
| `jwksUri` | from metadata | The OAuth server's `jwks_uri`. Must be `https`, except on a loopback host. |
| `introspection` | none | `{ clientId, clientSecret, endpoint?, cacheTtlMs?, allowMissingAudience? }`: check tokens by RFC 7662 introspection. See below. |
| `introspectJwts` | `false` | With both `jwksUri` and `introspection`: after a JWT's signature and claims check out, also introspect it, so a token revoked at the OAuth server is refused before it expires. |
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

**Several issuers.** A JWT is routed to its issuer by its `iss` claim, before verification, and that issuer's validator re-checks `iss` on the verified claims. An issuer not in the list is refused before any request is sent to an OAuth server. A token that is not a JWT is opaque and names no issuer, so it goes to the one issuer configured for introspection. Only one issuer may have `introspection`; construction throws otherwise, as it does for an empty list or an issuer listed twice.

JWT validation checks the signature, `iss`, `aud`, `exp` (required), `nbf` (if present) and `sub` (required). The client is read from `client_id` or `azp`. Tokens with a `crit` header are rejected.

### `OAuthIntrospectionOptions`

| Option | Default | Purpose |
| --- | --- | --- |
| `clientId`, `clientSecret` | required | This server's own client credentials at the OAuth server, sent as HTTP Basic. |
| `endpoint` | from metadata | The `introspection_endpoint`. Must be `https`, except on a loopback host. `createIntrospectionValidator` needs it given; `createOAuthValidator` can discover it. |
| `cacheTtlMs` | 60 seconds | How long a positive answer is reused, never past the token's `exp`. `0` disables the cache. "Not active" answers and failures are not cached. |
| `allowMissingAudience` | `false` | Accept an active token whose introspection response has no `aud`. Off by default: without an audience there is no proof the token was issued for this server. |

An introspected token must be reported `active`, must not be reported as another token type (`token_type` other than `bearer` or `access_token`), and passes the same issuer, audience, expiry and not-before checks. Its subject is `sub`, or `client_id` when there is no `sub`.

Introspection needs this server's own client at the OAuth server, so it fits a tenant you run. Tokens from another organisation's tenant can only be verified by public keys, as JWTs.

### Provider presets

There is no provider-wide default: every customer of Auth0, Okta, Entra or Keycloak has their own OAuth server, and trusting "Auth0" would accept tokens issued in anyone's tenant. A preset takes the values that name **your** tenant and fills in that provider's exact issuer string and endpoints.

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
| `PROOF_INVALID` | The verifier refused the request proof: a bad signature, another audience, another body, a replayed nonce, a revoked credential. `reasons` carries the verifier's codes. | 401 `invalid_token` |
| `PROOF_LEVEL_INSUFFICIENT` | The call verified below the tool's minimum Card level (`LevelError`, with `derivedLevel` and `requiredLevel`). | 401 `insufficient_user_authentication` |
| `OAUTH_TOKEN_INVALID` | A bearer token failed validation, or bearer tokens are not configured. | 401 `invalid_token` |
| `LEGACY_KEY_INVALID` | `legacy.validate` did not know the key, and no OAuth issuer took it. | 401 `invalid_token` |
| `CREDENTIALS_REQUIRED` | A legacy or third-party OAuth caller asked for a tool kept for verified agents (`CredentialsRequiredError`, with `upgrade`). | 401 `insufficient_user_authentication`, with the `upgrade` body |
| `CREDENTIAL_CONFLICT` | Ambiguous credentials: two `Authorization` headers, a malformed one, a chain without a proof next to a bearer token, or forwarding headers next to a `_meta` proof. | 400 `invalid_request` |
| `KYAOS_REJECTED` | A KYA-OS session or handshake was refused (unknown, expired or another agent's session). | 400 `invalid_request` |
| `INSUFFICIENT_SCOPE` | The caller lacks a required scope (`ToolScopeError`). | 403 `insufficient_scope`, with `scope="…"` |
| `TOOL_NOT_PERMITTED` | `toolScopes` is set and the tool is not in it. | 403 `insufficient_scope` |
| `RESOURCE_NOT_PERMITTED`, `PROMPT_NOT_PERMITTED` | The resource or prompt is not in `resourceScopes` / `promptScopes`. | 403 `insufficient_scope` |
| `NEEDS_AUTHORIZATION` | No service visa covers the tool, without `kyaos` (with `kyaos` it is a 200 tool result). | 403 `needs_authorization` |
| `RESUME_REFUSED` | A `needs_authorization` retry was refused. | 403 `insufficient_scope` |

Every mapped response carries two challenges in one `WWW-Authenticate` header, `Bearer …` and `KyaOS …`, each with
`resource_metadata`. On a missing scope, each challenge also carries `scope="…"` listing every scope the tool requires
(RFC 6750), so a client can ask its OAuth server for them and retry once.

Under `kyaos`, a refusal body also carries the signed `denied` proof at `_meta["org.kya-os/response-proof"]`. An agent
that has a passport but no service visa for the tool is not answered with a plain refusal when `needsAuthorization` is set: it gets
[`needs_authorization`](#needs_authorization-and-consent).

Other errors map to `undefined`: handle them as server errors. That includes `AuthorizationServerUnavailableError`,
thrown when the OAuth server's metadata, JWKS or introspection endpoint cannot be reached or returns something
unusable. The caller's token was not shown to be bad, so answer 5xx, never 401. The gate answers 503 with `Retry-After: 5`.

## Upgrading from 3.x

4.0.0 is a major release. `authMethod`, on the caller and on `ToolAuditEvent`, now also takes `'helix-oauth'` and
`'legacy'`, so an exhaustive `switch` needs the new cases. The caller gains `principal`, and typed authorization
evidence carries `verificationCode`: tests that compare them whole need the new members. Nothing else changes unless
you set `helixOAuth()`, `legacy` or `credentialsRequired`.

## Removed since earlier releases

| Removed | Use instead |
| --- | --- |
| `attachHelixVP()`, `AttachHelixVPOptions` | `kyaos.withRequestProof()` in `@helixid/sdk-js`. There are no Verifiable Presentations. |
| `Authorization: HelixVP`, the `X-Helix-VP` header, `_meta["x-helix-vp"]` | The request proof in the MCP request's `_meta`. |
| The `client` and `allowSelfSigned` options | `verifier`. Verification runs in-process; no `HelixClient` is needed. |
| `createHelixAuditSink()`, `createHelixAuditReporter()` (2.0.0) | Nothing. The gate sends audit by itself. |
| `createHelixConsent()`, `ConsentUserUnknownError` (3.0.0) | `createServiceLoginConsent()`: consent starts at the service's own login. |
| `hopLifetimeSeconds` (2.0.0) | Nothing. The user picks the duration on the consent page; a service visa is never renewed. |
