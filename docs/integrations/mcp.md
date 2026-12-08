---
id: mcp
title: MCP (Model Context Protocol)
sidebar_label: MCP
sidebar_position: 2
description: Put any MCP server behind HelixID — accept HelixID agents and standard OAuth clients, enforce scopes per tool, and audit every call.
---

# MCP (Model Context Protocol)

MCP is where agent identity gets concrete: a tool call either runs or it doesn't. [`@helixid/mcp-middleware`](../sdk/mcp.md)
puts one decision in front of every tool: who is calling, are they allowed to call **this** tool, and a record of the
answer. The Python counterpart is [`helix_mcp_middleware`](../sdk/sdk-py.md#helix_mcp_middleware).

It accepts two kinds of caller, so existing clients keep working:

- **HelixID agents** sign a proof for each request. The gate verifies it in the service's own process.
- **Standard MCP OAuth 2.1 clients** send a bearer access token, validated against your authorization server.

Either way the caller ends up with a set of scopes, checked against the scopes you require for the tool being called.

```bash
npm install @helixid/mcp-middleware @helixid/sdk-js @modelcontextprotocol/sdk
```

:::note
To see the gate running before you wire anything, follow the [MCP Quickstart](../get-started/mcp-quickstart.md).
:::

## How a tool call is decided

1. **Find the credential.** A HelixID agent's request proof is in the MCP request's `params._meta`, on any transport,
   including stdio. An OAuth client's token is in `Authorization: Bearer <token>`. Tool arguments are never read for
   credentials.
2. **Authenticate.** A request proof is verified in-process. The verifier resolves the agent's DID document and Entity
   Card, and checks the proof, the agent's attestations, its grant and revocation status. The HelixID API is not asked
   per call. A bearer token is validated against the authorization server that issued it: a JWT against that server's
   JWKS (issuer, audience, expiry, signature), an opaque token by RFC 7662 introspection.
3. **Work out the scopes.** For an agent: its verified attestations ∩ the allowed action of its grant's last hop ∩ the
   scopes this server offers. For an OAuth client: the token's `scope` (or `scp`) claim.
4. **Authorize the tool.** A tool not listed in `toolScopes` is **denied by default**, and a listed tool needs every
   scope in its list.
5. **Audit.** The decision — allowed or denied, which tool, who asked — is sent to the audit log.
6. **Run the tool**, or refuse. Nothing about identity reaches your tool code.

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
only to accept OAuth clients. A bearer token sent to a server with no OAuth configured is rejected.

The gate is one middleware for Express, Connect or `node:http`, and an ASGI middleware in Python. It serves the
[RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) metadata, checks every request, and answers refusals itself.
`initialize` and `tools/list` stay open, so any client can see what the server offers before it identifies itself.

### Trusting authorization servers

`oauth` takes one authorization server or an array of them, so agents from different identity providers can share one
MCP server:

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

- **Any standards-based server needs only `{ issuer, audience }`.** The `jwks_uri` (and, with `introspection`, the
  `introspection_endpoint`) are read from the issuer's metadata on first use. Give `jwksUri` or `introspection.endpoint`
  yourself to skip discovery.
- **Presets name your tenant, not a provider.** `entra`, `auth0`, `okta` and `keycloak` turn a tenant ID or domain into
  that provider's exact issuer string and endpoints. There is no "trust Auth0": every customer of those providers has
  their own authorization server, and the one you trust has to be yours.
- **JWTs are routed by `iss`.** A token goes to the issuer it names, which then verifies it; an issuer not in the list is
  refused before any request is sent to an authorization server.
- **Opaque tokens are introspected.** Add `introspection: { clientId, clientSecret }`, this server's own client at the
  authorization server, to one issuer. Only one issuer may use introspection, because an opaque token does not say who
  issued it. Set `introspectJwts: true` on that issuer to also introspect its JWTs, so a revoked token is refused before
  it expires.
- **Scopes can come from other claims.** `scopeClaims` names the claims to read; the default is `scope` and `scp`, and
  the `entra` preset reads `scp` and `roles`.

`validateOAuthToken: async (token) => ({ sub, scopes })` remains for credentials no standard describes, such as your own
API keys presented as bearers. Use it or `oauth`, not both. The option tables are in the
[package reference](../sdk/mcp.md#oauthissueroptions).

### What a refusal looks like

An MCP OAuth client starts discovery when an HTTP request comes back **401** with a `WWW-Authenticate` header. A tool
result marked as an error does not do that. So the gate answers refusals as real HTTP responses:

| Situation | Status | Challenge |
| --- | --- | --- |
| No credential | 401 | `Bearer` and `KyaOS`, each with `resource_metadata` |
| Invalid or expired token, a request proof that fails verification | 401 | `error="invalid_token"` |
| Conflicting credentials | 400 | `error="invalid_request"` |
| Missing scope | 403 | `error="insufficient_scope"`, `scope="…"` listing the scopes the tool requires |
| A tool not in `toolScopes` | 403 | `error="insufficient_scope"` |

The `scope` attribute on a 403 lets an OAuth client request the missing scopes from its authorization server and retry.

A fault that is not the caller's — the authorization server's metadata, keys or introspection endpoint cannot be
reached — is answered 5xx, never 401: the caller's token was not shown to be bad.

The [order-management sample](../get-started/mcp-quickstart.md) is a complete server wired this way.

## Agents that are not yet authorized

An agent can call a tool on its own attestations, with no grant. A tool that needs the user's consent sets
`requireDelegation`:

```typescript
tools: { refund_order: { requireDelegation: true } },
```

An agent with a DID but no grant for that tool still sends a signed request proof. The gate answers
`needs_authorization` with a consent link and a resume token. The user approves, and the agent retries with the resume
token. A `401` is only for callers with no DID. The `needsAuthorization` option turns this on; see the
[package reference](../sdk/mcp.md#options).

## Calling a protected tool (HelixID agent)

The agent signs a proof for the request and puts it in the request's `_meta`:

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { HelixCustodialSigner, kyaos } from '@helixid/sdk-js';

const signer = new HelixCustodialSigner({
  apiUrl: 'https://api.helixid.dev',
  did: process.env.AGENT_DID!,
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
    os.environ["AGENT_DID"],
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

This signer is for a Helix-held key, the default. An agent that holds its own key uses `EnvSigner`; nothing else
changes. See [Choosing key custody](../get-started/installation-and-modes.md#choosing-key-custody).

OAuth clients need nothing from HelixID: they follow the server's `WWW-Authenticate` challenge and the RFC 9728 metadata
to the authorization server, exactly as with any protected MCP server.

## The audit trail

The gate sends audit by itself. There is no audit set-up step.

- It needs `HELIX_API_KEY` in the service's environment. An API key is tied to one service: it can only write audit for
  that service.
- It sends to `https://api.helixid.dev`, and also to `HELIX_API_URL` when that is set to a different address, such as a
  self-hosted HelixID server.
- A failed audit write logs a warning and the tool call still runs.
- At startup the gate prints `HelixID: audit OK`, or the exact reason it is not.

## Replay

A request proof cannot be replayed. It is bound to one request body and one service, carries a nonce, and lives 60
seconds at most. The verifier keeps the nonces it has seen and refuses a second use. With several instances of a
service, give them one shared nonce store.

## Why MCP is a good fit

An MCP server frequently sits at an organizational boundary — the tools belong to one party, the agent to another. That
is where a bearer token alone is weakest: it proves possession of a secret and nothing about who authorized this agent to
do this thing, and revoking it breaks every other caller holding the same key.

A request proof is signed with the agent's own key, is bound to one service and one request, expires in a minute, and
rests on credentials that can be revoked individually. Accepting OAuth on the same server means you can adopt this
without turning existing clients away. See [Comparisons](../comparisons/why-not-just-use.md).
