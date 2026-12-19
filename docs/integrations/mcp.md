---
id: mcp
title: MCP (Model Context Protocol)
sidebar_label: MCP
sidebar_position: 2
description: Put any MCP server behind HelixID — accept HelixID agents, MCP clients signed in through HelixID OAuth, standard OAuth clients and your own keys, enforce scopes per tool, and audit every call.
---

# MCP (Model Context Protocol)

MCP is where agent identity gets concrete: a tool call either runs or it doesn't. [`@helixid/mcp-middleware`](../sdk/mcp.md)
puts one decision in front of every tool: who is calling, are they allowed to call **this** tool, and a record of the
answer. The Python counterpart is [`helix_mcp_middleware`](../sdk/sdk-py.md#helix_mcp_middleware), with the same option
names in snake case.

It accepts several kinds of caller, so existing clients keep working:

- **HelixID agents** sign a request proof for each call. The gate verifies it in the service's own process.
- **MCP clients signed in through HelixID OAuth** send an access token from HelixID's authorization server. They need
  no SDK and come in as verified agents.
- **Standard MCP OAuth 2.1 clients** send a bearer access token, validated against your OAuth server.
- **Your own API keys**, while clients move over (the `legacy` option).

Every way, the caller ends up as one principal with a set of scopes, checked against the scopes you require for the tool
being called. Tools can also be kept for verified agents only. See [MCP Access](../concepts/mcp-access.md).

```bash
npm install @helixid/mcp-middleware @helixid/sdk-js @modelcontextprotocol/sdk
# Python: pip install "helixid-sdk-py[mcp-middleware]"   (Python 3.10 or later)
```

:::note
To see the gate running before you wire anything, follow the [MCP Quickstart](../get-started/mcp-quickstart.md).
:::

## How a tool call is decided

1. **Open methods pass.** `initialize`, `notifications/initialized` and `tools/list` need no credential, so any client
   can see what the server offers. Change the list with `openMethods` (`[]` opens nothing).
2. **Find the credential.** A HelixID agent's request proof is in `params._meta["org.kya-os/request-proof"]`, and its
   delegation chain, when it acts for someone, in `params._meta["org.kya-os/delegation-chain"]`. This works on any
   transport, stdio included. An OAuth client's token is in `Authorization: Bearer <token>`. Tool arguments are never
   read for credentials.
3. **Authenticate.** A request proof is verified in-process. The verifier resolves the agent's DID document and Entity
   Card, and checks the proof, the agent's base visas (capability attestations, `CapabilityAttestationCredential`),
   the chain and revocation status. The HelixID API is not asked per call, so calls are decided with it unreachable. A
   bearer token is validated against the authorization server that issued it: a JWT against that server's JWKS (issuer,
   audience, expiry, signature), an opaque token by RFC 7662 introspection.
4. **Work out the scopes.** For an agent: its verified base visas ∩ the allowed action of the last service visa (a
   grant, `DelegationCredential`) in its chain ∩ the scopes this server offers. An agent with no chain acts on its own
   authority: the capabilities in its base visas that this server offers. For an OAuth client: the token's `scope` (or
   `scp`) claim.
5. **Authorize the tool.** A tool not listed in `toolScopes` is **denied by default**, and a listed tool needs every
   scope in its list.
6. **Check the level.** A HelixID agent's call must reach the tool's minimum [level](#levels), `L3` by default.
7. **Audit.** The decision (allowed or denied, which tool, who asked) is sent to the [audit trail](#the-audit-trail).
8. **Run the tool**, or refuse. Nothing about identity reaches your tool code.

## Protecting a server

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { helixMcpGate } from '@helixid/mcp-middleware';

const resource = 'https://mcp.example.com/mcp'; // this server's MCP endpoint

app.use(helixMcpGate({
  resource,

  // HelixID agents: request proofs, verified in this process.
  verifier: { serviceDid: 'did:web:mcp.example.com' }, // this server's DID

  // OAuth clients: access tokens whose audience is this server. The issuer URL is
  // enough: its keys are read from its metadata.
  oauth: { issuer: 'https://as.example.com', audience: resource },

  toolScopes: {
    lookup_order: ['orders:read'],
    refund_order: ['orders:admin'],
  },
}));
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_mcp_middleware import HelixMcpGate, LocalVerifierOptions, OAuthIssuerOptions

resource = "https://mcp.example.com/mcp"  # this server's MCP endpoint

app = HelixMcpGate(
    mcp_app,  # the MCP Streamable HTTP app
    resource=resource,
    # HelixID agents: request proofs, verified in this process.
    verifier=LocalVerifierOptions(service_did="did:web:mcp.example.com"),  # this server's DID
    # OAuth clients: access tokens whose audience is this server.
    oauth=OAuthIssuerOptions(issuer="https://as.example.com", audience=resource),
    tool_scopes={
        "lookup_order": ["orders:read"],
        "refund_order": ["orders:admin"],
    },
)
```

</TabItem>
</Tabs>

Accept one kind of caller or both. `verifier` is only needed to accept HelixID agents; `oauth` (or `validateOAuthToken`)
only to accept OAuth clients. A bearer token sent to a server with no OAuth configured is refused
(`OAUTH_TOKEN_INVALID`).

The gate is one middleware for Express, Connect or `node:http`, and an ASGI middleware in Python. It is for stateless
Streamable HTTP with JSON responses. It serves the [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) metadata at
`/.well-known/oauth-protected-resource<path>`, checks every request on the MCP path, and answers refusals itself. Other
paths go to the next handler. Anything but `POST` on the MCP path gets `405`, and a body over `maxBodyBytes` (1 MB by
default) gets `413`.

`verifier` takes the verifier's settings, as above, or a verifier built with `createLocalVerifier`
(`create_local_verifier`). Its defaults: every base visa issuer is trusted (`trustedIssuers: '*'`), an agent with no
chain may act on its own base visas (`allowOwnAuthority: true`), every service visa in a chain must name who it acts
for (`requireLinkOrigin: true`), and a carried chain is at most 10 service visas (`maxChainLength`). The
[package reference](../sdk/mcp.md#options) lists every option.

### Where the gate reads credentials

| Caller | Where | Read as |
| --- | --- | --- |
| HelixID agent | `params._meta["org.kya-os/request-proof"]` | The request proof. Required for `L3` |
| HelixID agent acting for someone | `params._meta["org.kya-os/delegation-chain"]` | The chain of service visas, root to leaf |
| OAuth client | `Authorization: Bearer <token>` | The access token. Any other `Authorization` scheme counts as no credential |

A bearer token sent **with** a request proof is not a second caller. It is the proof's sender constraint: when the
token carries a `cnf.jkt`, it must match the key that signed the proof.

Ambiguous credentials are refused with `CREDENTIAL_CONFLICT` (400), never resolved by picking one:

- two `Authorization` headers;
- an `Authorization` header that is not `<scheme> <value>`;
- a delegation chain **without** a request proof, plus a bearer token;
- a call forwarded by another service (`KYA-OS-Delegation-*` headers) that also carries a proof or chain in `_meta`.

### Trusting OAuth servers

`oauth` takes one OAuth server or an array of them, so agents from different identity providers can share one
MCP server:

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { auth0, entra, keycloak, okta } from '@helixid/mcp-middleware';

oauth: [
  entra({ tenantId: '<directory id>', audience: '<API application id>' }),
  auth0({ domain: 'tenant.us.auth0.com', audience: resource }),
  okta({ domain: 'dev-1.okta.com', audience: resource, introspection: { clientId: '...', clientSecret: '...' } }),
  keycloak({ baseUrl: 'https://id.example.com', realm: 'shop', audience: resource }),
  { issuer: 'https://as.example.com', audience: resource },
],
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_mcp_middleware import OAuthIntrospectionOptions, OAuthIssuerOptions, auth0, entra, keycloak, okta

oauth = [
    entra("<directory id>", "<API application id>"),
    auth0("tenant.us.auth0.com", resource),
    okta("dev-1.okta.com", resource, introspection=OAuthIntrospectionOptions(client_id="...", client_secret="...")),
    keycloak("https://id.example.com", "shop", resource),
    OAuthIssuerOptions(issuer="https://as.example.com", audience=resource),
]
```

</TabItem>
</Tabs>

- **Any standards-based server needs only `{ issuer, audience }`.** The `jwks_uri` (and, with `introspection`, the
  `introspection_endpoint`) are read from the issuer's metadata on first use. Give `jwksUri` or `introspection.endpoint`
  yourself to skip discovery.
- **Presets name your tenant, not a provider.** `entra`, `auth0`, `okta` and `keycloak` turn a tenant ID or domain into
  that provider's exact issuer string and endpoints. There is no "trust Auth0": every customer of those providers has
  their own OAuth server, and the one you trust has to be yours.
- **JWTs are routed by `iss`.** A token goes to the issuer it names, which then verifies it; an issuer not in the list is
  refused before any request is sent to an OAuth server.
- **Opaque tokens are introspected.** Add `introspection: { clientId, clientSecret }`, this server's own client at the
  OAuth server, to one issuer. Only one issuer may use introspection, because an opaque token does not say who
  issued it. Set `introspectJwts: true` on that issuer to also introspect its JWTs, so a revoked token is refused before
  it expires.
- **Scopes can come from other claims.** `scopeClaims` names the claims to read; the default is `scope` and `scp`, and
  the `entra` preset reads `scp` and `roles`.
- **`requireAccessTokenType: true`** accepts only JWTs typed `at+jwt`.

`validateOAuthToken: async (token) => ({ sub, scopes })` remains for credentials no standard describes. Use it or
`oauth`, not both. For your own API keys, the `legacy` option is the better fit: key callers are identified as such,
audited as key-based, and can be refused for tools kept for verified agents
([MCP Access](../concepts/mcp-access.md#your-own-keys-while-clients-move-over)). HelixID's own authorization server is
the `helixOAuth()` entry ([HelixID OAuth](../sdk/mcp.md#helixid-oauth)). The option tables are in the
[package reference](../sdk/mcp.md#oauthissueroptions).

### What a refusal looks like

An MCP OAuth client starts discovery when an HTTP request comes back **401** with a `WWW-Authenticate` header. A tool
result marked as an error does not do that. So the gate answers refusals as real HTTP responses. Every challenge names
two schemes, `Bearer` and `KyaOS`, each with `resource_metadata` pointing at the RFC 9728 metadata. The body is plain
JSON: `{ "error": ..., "error_description": ... }`.

| Situation | Code | Status | `error` in the challenge |
| --- | --- | --- | --- |
| No credential on a method that needs one | `PROOF_MISSING` | 401 | none: `Bearer resource_metadata="…", KyaOS resource_metadata="…"` |
| A request proof that fails verification (signature, audience, replay, expiry, chain, revocation, card) | `PROOF_INVALID` | 401 | `invalid_token` |
| A bad or expired bearer token, or one sent to a server with no OAuth | `OAUTH_TOKEN_INVALID` | 401 | `invalid_token` |
| A verified agent below the tool's minimum level | `PROOF_LEVEL_INSUFFICIENT` | 401 | `insufficient_user_authentication` |
| Conflicting credentials | `CREDENTIAL_CONFLICT` | 400 | `invalid_request` |
| A tool not in `toolScopes` | `TOOL_NOT_PERMITTED` | 403 | `insufficient_scope` |
| A resource or prompt not in `resourceScopes` / `promptScopes` | `RESOURCE_NOT_PERMITTED`, `PROMPT_NOT_PERMITTED` | 403 | `insufficient_scope` |
| A listed tool, but the caller lacks a scope | `INSUFFICIENT_SCOPE` | 403 | `insufficient_scope`, with `scope="…"` listing every scope the tool requires |
| An agent that is not yet authorized | `needs_authorization` | 200 or 403 | see [below](#agents-that-are-not-yet-authorized) |
| A refused resume retry | `RESUME_REFUSED` | 403 | `insufficient_scope` |
| An unknown, expired or foreign KYA-OS session | `KYAOS_REJECTED` | 400 | `invalid_request` |

A `PROOF_INVALID` refusal carries the verifier's reason codes (`nonce_replayed`, `audience_mismatch`,
`status_revoked`, `attenuation_violation`, ...). A `PROOF_LEVEL_INSUFFICIENT` body adds `derivedLevel` and
`requiredLevel`. The `scope` attribute on a 403 lets an OAuth client request the missing scopes from its authorization
server and retry.

A fault that is not the caller's is never a 401: the caller's credential was not shown to be bad. An OAuth server
whose metadata, keys or introspection endpoint cannot be reached gets `503` with `Retry-After: 5` and
`{ "error": "temporarily_unavailable" }`. Any other server fault gets `500` with `{ "error": "server_error" }`.

The [order-management sample](../get-started/mcp-quickstart.md) is a complete server wired this way.

## Levels

Every verified agent call comes to a level. The gate works it out per call; it never trusts a level an agent's card
claims.

| Level | What the call showed |
| --- | --- |
| `L1` | Not every capability the agent declares has a base visa from an issuer this server trusts |
| `L2` | Every capability has a base visa, but the call has no verified request proof (a chain sent alone, or a call forwarded by another service), or a revocation status came from the cache |
| `L3` | Every capability has a base visa, the request proof was signed with the agent's own key, and every revocation status was read live |
| `L3-minus` | `L3`, but the proof is not tied to an OAuth token's `cnf` key. It counts as `L3` unless `l3MinusSatisfiesL3: false` |

Every tool demands `L3` by default. A tool that demands `L3` reads revocation status live, past the cache. Lower it for
the whole server with `minimumLevel`, or per tool:

```typescript
tools: { lookup_order: { minimumLevel: 'L2' } },   // Python: tools={"lookup_order": {"minimum_level": "L2"}}
```

The level is checked after the scopes. OAuth clients carry no level and are not checked.

## Agents that are not yet authorized

An agent can call a tool on its own base visas, with no chain. A tool that must have the user's consent
sets `requireDelegation`, so the agent's own authority no longer counts there:

```typescript
tools: { refund_order: { requireDelegation: true } },   // Python: tools={"refund_order": {"require_delegation": True}}
```

An agent with a passport (its DID) but no service visa for the tool still sends a signed request proof, and it is not refused with a 401. With
the `needsAuthorization` option set, the gate answers `needs_authorization`:

```json
{
  "error": "needs_authorization",
  "message": "refund_order requires delegation with scope: orders:admin",
  "authorizationUrl": "https://mcp.example.com/consent?start=…",
  "resumeToken": "…",
  "expiresAt": 1765190400,
  "scopes": ["orders:admin"],
  "helixConsent": { "helixUrl": "https://api.helixid.dev", "ref": "…" }
}
```

- **With the KYA-OS runtime** (`kyaos`, see [Response proofs](#response-proofs-and-discovery)), the challenge is the
  call's tool result: HTTP `200`, `isError: true`, the challenge as text and as `structuredContent`, and a signed
  response proof with outcome `needs_authorization` over the whole result. The `authorizationUrl` is covered by the
  service's signature, and the agent's SDK checks it before showing the link.
- **Without it**, the challenge is an unsigned `403` with `error="needs_authorization"` and the challenge as the body.

A `401` stays for callers with no credential (`PROOF_MISSING`), a credential that fails (`PROOF_INVALID`,
`OAUTH_TOKEN_INVALID`) or a call below the tool's level.

### Sending the user to the service's own login

The link points at the service's own page, never straight at Helix. `createServiceLoginConsent` builds it:

1. Per challenge it keeps what the agent asked for (agent, tool, scopes) under a fresh start id, and answers
   `loginUrl?start=<id>`.
2. The service's page signs the user in, however the service does that, then calls `start(startId, userId)`. That creates
   the consent request at Helix and signs a single-use consent pass. The service redirects the user to Helix's consent
   page with it. If the user already gave this agent a live service visa that covers the request, no page is shown.
3. On Helix's page the user sees the requested scopes as ticked checkboxes, can untick any, and picks how long the
   service visa lasts (5 minutes, 1 hour, 1 day, 7 days, 30 days, or the service's `windowSeconds`, whichever is
   shorter). Helix runs no login of its own: it opens the page only with the service's pass. The service visa is signed
   with the user's key and is never renewed.
4. The agent finds the service visa and retries the call with the resume token (`_kyaos_resume`) and the service visa
   (`_kyaos_delegation`). `consentRetryAuthorizer` verifies the service visa with the local verifier, and the usual scope
   check runs on what it allows. Finishing consent alone never authorizes a call.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { kyaos } from '@helixid/sdk-js';
import {
  consentRetryAuthorizer, createKyaOs, createLocalVerifier, createNeedsAuthorization,
  createServiceLoginConsent, helixMcpGate, nonceStoreFromEnv,
} from '@helixid/mcp-middleware';

const serviceDid = 'did:web:mcp.example.com';
const signer = new kyaos.EnvSigner({ did: serviceDid, envVar: 'SERVICE_SIGNING_KEY' });

const consent = createServiceLoginConsent({
  helixUrl: 'https://api.helixid.dev',
  serviceDid,
  signer,                                       // must be the service DID
  windowSeconds: 7 * 24 * 3600,                 // the longest a user may allow
  loginUrl: 'https://mcp.example.com/consent',  // this service's own page
});

const verifier = createLocalVerifier({ serviceDid, nonceStore: await nonceStoreFromEnv() });
const needsAuthorization = createNeedsAuthorization({
  authorizationUrl: consent.authorizationUrl,
  authorizer: consentRetryAuthorizer(verifier), // the default refuses every retry
});
await needsAuthorization.ready();
const kya = createKyaOs({ signer, nonceStore: verifier.nonceStore });
await kya.ready();

app.use(helixMcpGate({
  resource: 'https://mcp.example.com/mcp',
  serviceDid,
  verifier,
  kyaos: kya,
  needsAuthorization,
  toolScopes: { refund_order: ['orders:admin'] },
  tools: { refund_order: { requireDelegation: true } },
}));

// The service's own consent page. requireLogin is your own login, whatever it is.
app.get('/consent', requireLogin, async (req, res) => {
  const { url } = await consent.start(String(req.query.start), req.user.id);
  res.redirect(url ?? '/consent/done');
});
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_sdk import kyaos
from helix_mcp_middleware import (
    HelixMcpGate, KyaOsOptions, LocalVerifierOptions, NeedsAuthorizationOptions,
    consent_retry_authorizer, create_kyaos, create_local_verifier, create_needs_authorization,
    create_service_login_consent, nonce_store_from_env,
)

service_did = "did:web:mcp.example.com"
signer = kyaos.EnvSigner(did=service_did, env_var="SERVICE_SIGNING_KEY")

consent = create_service_login_consent(
    "https://api.helixid.dev",
    service_did,
    signer,                               # must be the service DID
    7 * 24 * 3600,                        # window_seconds: the longest a user may allow
    "https://mcp.example.com/consent",    # login_url: this service's own page
)

nonce_store = nonce_store_from_env()
verifier = create_local_verifier(LocalVerifierOptions(service_did=service_did, nonce_store=nonce_store))
needs_authorization = create_needs_authorization(NeedsAuthorizationOptions(
    authorization_url=consent.authorization_url,
    authorizer=consent_retry_authorizer(verifier),  # the default refuses every retry
))

app = HelixMcpGate(
    mcp_app,
    resource="https://mcp.example.com/mcp",
    service_did=service_did,
    verifier=verifier,
    kyaos=create_kyaos(KyaOsOptions(signer=signer, nonce_store=nonce_store)),
    needs_authorization=needs_authorization,
    tool_scopes={"refund_order": ["orders:admin"]},
    tools={"refund_order": {"require_delegation": True}},
)

# The service's own consent page, after it has signed the user in:
#   started = consent.start(request.query_params["start"], user_id)
#   redirect to started.url
```

</TabItem>
</Tabs>

- The resume token is opaque, bound to the agent, the tool and the scopes, single use, and expires after
  `ttlSeconds` (600 s by default). A refused retry is `RESUME_REFUSED` with a reason such as `resume_token_unknown`,
  `resume_token_agent_mismatch` or `delegation_refused`.
- A start id is also single use and lives `startTtlSeconds` (600 s by default). An unknown, used or expired one throws
  `ConsentStartUnknownError`: tell the user to go back to the agent and try again.
- `consent.withdraw(consentId)` withdraws a user's consent; Helix revokes the service visa.
- Every challenge is audited as a denied call with reason `needs_authorization`.
- `authorizationUrl` may also be any http(s) URL of your own, or a function returning one.

On the agent side, `kyaos.helixTransport(url, { appUserId })` and `kyaos.consent.callWithConsent(call, { appUserId, ... })`
(`helix_transport(url, app_user_id=...)` and `call_with_consent(..., app_user_id=...)` in Python) run this loop: they verify the
signed challenge, surface the link, and retry with the service visa once the user has approved.

## Calling a protected tool (HelixID agent)

The agent signs a proof for the request and puts it in the request's `_meta`:

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { HelixCustodialSigner, kyaos } from '@helixid/sdk-js';

const signer = new HelixCustodialSigner({
  apiUrl: 'https://api.helixid.dev',
  did: process.env.HELIX_AGENT_DID!,
  apiKey: process.env.HELIX_API_KEY!, // this agent's API key
});

const request = await kyaos.withRequestProof(
  { name: 'lookup_order', arguments: { orderId: 'ORD-1001' } },
  signer,
  { audience: 'did:web:mcp.example.com' }, // add `chain` when acting under a grant
);
// request is { method: 'tools/call', params }: a normal MCP JSON-RPC call, POSTed to the server's /mcp
```

</TabItem>
<TabItem value="py" label="Python">

```python
import os
from helix_sdk import HelixCustodialSigner, kyaos

signer = HelixCustodialSigner(
    os.environ["HELIX_AGENT_DID"],
    api_url="https://api.helixid.dev",
    api_key=os.environ["HELIX_API_KEY"],  # this agent's API key
)

request = kyaos.with_request_proof(
    {"name": "lookup_order", "arguments": {"orderId": "ORD-1001"}},
    signer,
    audience="did:web:mcp.example.com",  # add chain=... when acting under a grant
)
# request is {"method": "tools/call", "params": ...}: a normal MCP JSON-RPC call, POSTed to the server's /mcp
```

</TabItem>
</Tabs>

Each proof is bound to that request's body and to the service, carries a nonce and lives 60 seconds at most, so sign
every request afresh.

This signer is for a Helix-held key, the default on the hosted service. An agent that holds its own key uses
`kyaos.EnvSigner`; nothing else changes. See [Choosing key custody](../get-started/installation-and-modes.md#choosing-key-custody).

OAuth clients need nothing from HelixID: they follow the server's `WWW-Authenticate` challenge and the RFC 9728 metadata
to the OAuth server, exactly as with any protected MCP server.

## Response proofs and discovery

With `kyaos: createKyaOs({ signer })` (`create_kyaos(KyaOsOptions(signer=...))` in Python), the server signs what it
answers:

- **Response proofs.** Every tool call outcome carries a detached EdDSA signature by the service's key at
  `_meta["org.kya-os/response-proof"]`, as `{ jws, meta }`. `meta` names the server DID, the request hash, the outcome
  (`allowed`, `needs_authorization` or `denied`) and, for the first two, a hash of the result. A refusal carries its
  `denied` proof in the error body. The agent checks it with
  `kyaos.verifyResponseProof(result, serverDid, resolveDid, { request })` (`kyaos.verify_response_proof` in Python), so
  a changed answer is caught.
- **Handshake and sessions.** The runtime adds a `_kyaos_handshake` tool, open to agents with no credential. It opens a
  session (`kyaos_<uuid>`, idle timeout 30 minutes) that later calls name in a `_kyaos_session` argument. A call
  without a session is still decided from its credentials alone. `_kyaos*` arguments are removed before your tool runs.

The signer must be the service DID's key. `serverDid` defaults to the signer's DID, and `clockSkewSeconds` (30 to 600,
default 120) sets the handshake's time window. Await `kya.ready()` at startup.

**`/.well-known/mcp`.** Whenever the gate knows its DID (`serviceDid`, or the verifier's), it serves the KYA-OS discovery
document at the origin of `resource`: `version`, `serverDid`, `endpoints.tools` (and `endpoints.handshake` while sessions
are on), `clockSkewSeconds`, `capabilities` (`proofs` is true with the KYA-OS runtime), `supportedDidMethods` (`did:web`,
`did:key`) and `proofAlgorithms` (`EdDSA`). Agents' SDKs read the service DID, and whether answers are signed, from it.
The document is validated at startup. Its `serverDid` must be a `did:web` or `did:key`: for another method, set
`wellKnown: false`, or the gate throws `WellKnownMcpError` at startup. Behind a proxy, route `/.well-known/mcp` at the
origin root to the gate.

## The audit trail

The gate sends audit by itself. There is no audit set-up step.

- It needs `HELIX_API_KEY` in the service's environment and the service's DID (`serviceDid`, or the verifier's). An API
  key is tied to that one service. Without either, audit is off and the gate
  prints why, for example `HelixID: audit is off: HELIX_API_KEY is not set`.
- It sends to `https://api.helixid.dev` (`POST /v1/audit/submissions`), and also to `HELIX_API_URL` when that is set to
  a different address, such as a self-hosted HelixID server. `DEFAULT_HELIX_API_URL` replaces the first address, for
  local testing.
- At startup it checks the key (`POST /v1/audit/check`, which records nothing) and prints `HelixID: audit OK`, or
  `HelixID: audit is not working: <reason>`. The result is also on `gate.auditReady` (`gate.audit_ready`).
- It records every decision, allowed and refused, including refusals of callers it could not identify, and each call's
  life: `tool.call.started`, `completed`, `failed` or `denied`. It never records tool arguments, results, tokens or
  credentials. Tool names are left out unless `audit: { includeToolNames: true }`.

How a failed write is handled is `audit.delivery`:

| `delivery` | When a write fails |
| --- | --- |
| `best-effort` (default) | A warning, `HelixID: audit write failed: <reason>`, at most once every 30 seconds. The tool call still runs |
| `required` | The call's start must be recorded before the tool runs; if it cannot be, the tool does not run (`audit_delivery_failed`) |
| `buffered` | Events go to a durable outbox in `audit.outboxDir` and are delivered in order in the background, across restarts |

`audit: false` turns it off; an `McpAuditTrail` of your own sends it elsewhere.

## Replay

A request proof cannot be replayed. It is bound to one request body and one service, carries a nonce, and lives 60
seconds at most. The verifier keeps the nonces it has seen and refuses a second use (`nonce_replayed`).

### Several instances

By default each process keeps its own state. With several instances serving one DID, share it:

| State | Shared with |
| --- | --- |
| Replay store (nonces) | `KYAOS_NONCE_STORE=redis` with `KYAOS_REDIS_URL` (`redis://` or `rediss://`; key prefix `KYAOS_NONCE_KEY_PREFIX`, default `kyaos:nonce:`), or `KYAOS_NONCE_STORE=dynamo` with `KYAOS_DYNAMO_TABLE` (and `KYAOS_DYNAMO_KEY_ATTRIBUTE`, default `pk`; `KYAOS_DYNAMO_TTL_ATTRIBUTE`, default `expiresAt`; `KYAOS_DYNAMO_REGION`; `KYAOS_DYNAMO_ENDPOINT`). The default is `memory` |
| Resume tokens | Follow `KYAOS_NONCE_STORE`: Redis on `KYAOS_REDIS_URL` (prefix `KYAOS_RESUME_KEY_PREFIX`, default `kyaos:resume:`). With `dynamo` they stay in memory, with a warning: there is no DynamoDB resume-token store |
| Consent start ids | A shared `store` for `createServiceLoginConsent` (default `MemoryConsentStartStore`, one process) |
| Revocation status cache | `RedisStatusCacheStore` in the verifier's `statusCache` |
| DID document versions | `RedisRotationSequenceStore` as the verifier's `rotationSequenceStore` |

The gate reads `KYAOS_NONCE_STORE` itself when you pass verifier settings without a `nonceStore`. A verifier you build
with `createLocalVerifier` keeps its own store, in memory unless you pass `nonceStore` (for example
`await nonceStoreFromEnv()`). Redis needs the `ioredis` package and DynamoDB needs `@aws-sdk/client-dynamodb` and
`@aws-sdk/lib-dynamodb` (Python: `helixid-sdk-py[redis]` or `helixid-sdk-py[dynamo]`). AWS credentials come from the
AWS SDK's own chain. The store fails closed: an unknown store, a missing variable or a missing package stops the server
at startup, and nothing falls back to memory. One startup line names the store; a memory store with `NODE_ENV` or `ENV`
set to `production` also logs a warning. JavaScript and Python instances write the same keys, so they can share one
Redis or table. The [package reference](../sdk/mcp.md#stores) lists the store classes.

## Why MCP is a good fit

An MCP server frequently sits at an organizational boundary — the tools belong to one party, the agent to another. That
is where a bearer token alone is weakest: it proves possession of a secret and nothing about who authorized this agent to
do this thing, and revoking it breaks every other caller holding the same key.

A request proof is signed with the agent's own key, is bound to one service and one request, expires in a minute, and
rests on credentials that can be revoked individually. Accepting OAuth on the same server means you can adopt this
without turning existing clients away. See [Comparisons](../comparisons/why-not-just-use.md).
