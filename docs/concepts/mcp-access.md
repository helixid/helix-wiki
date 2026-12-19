---
id: mcp-access
title: "MCP access: KYA-OS, HelixID OAuth and your own keys"
sidebar_label: MCP Access
sidebar_position: 10
description: How one MCP gate accepts KYA-OS agents, MCP clients signed in through HelixID's OAuth authorization server, and a provider's existing API keys, hands every caller over as one principal, keeps chosen tools for verified agents, and counts it all in the console.
---

# MCP access: KYA-OS, HelixID OAuth and your own keys

An MCP server protected by HelixID's gate (`@helixid/mcp-middleware` 4.0, `helix_mcp_middleware` in Python) accepts
three kinds of caller on the same endpoint, and a fourth you may already have:

| How the caller gets in | Who it suits | Verified agent? |
| --- | --- | --- |
| **KYA-OS**: a request proof (and delegation chain) in the call's `_meta` | Agents built with a HelixID SDK, holding a passport (their DID) and visas | yes |
| **HelixID OAuth**: an access token from HelixID's authorization server | Any MCP client that speaks the MCP authorization spec, with no SDK and no keys of its own | yes |
| **Third-party OAuth**: an access token from Entra, Auth0, Okta, Keycloak or your own server | Callers you already sign in elsewhere | no |
| **Your own keys** (legacy): the API keys or tokens your service already issues | Existing clients, while they move over | no |

Whichever way a caller gets in, the gate hands it to your code as one **principal**: how it got in, a stable id, whether
it is a verified agent, its scopes, and, where they apply, the agent's DID, the subject, the issuer, the client and the
grant it rests on. Your tools look at one shape instead of four.

## HelixID OAuth: verified agents without an SDK

Most MCP clients (desktop apps, IDE assistants, hosted agents) already know how to sign in to an MCP server with OAuth:
on a 401 they read the server's RFC 9728 metadata, find its authorization server, register themselves, and send the
user's browser to sign in. HelixID runs that authorization server, so these clients become verified agents with no
HelixID code on their side.

What happens, end to end:

1. **You register your MCP server** at HelixID as an OAuth resource (`POST /v1/oauth/resources`): the server's URL, your
   service's DID, the scopes it offers, and your own login page as its `loginUrl`. On the hosted API this is a call with
   your signed-in account; see [HTTP API](../sdk/http-api.md#oauth-authorization-server-for-mcp-clients).
2. **Your gate points clients at HelixID.** With `helixOAuth({ helixUrl, resource })` (Python
   `helix_oauth(helix_url, resource)`), the gate accepts HelixID's tokens for your server and its RFC 9728 metadata names
   HelixID as the authorization server.
3. **The client registers and starts sign-in.** It finds HelixID in your metadata, registers by dynamic client
   registration (RFC 7591, open by default), and sends the browser to `/oauth/authorize` with PKCE and your server's URL
   as the `resource`.
4. **Your login page signs the user in.** HelixID sends the browser to your `loginUrl` with `?helix_authorization=<id>`.
   Your page signs the user in as usual, then signs a short-lived login assertion with your service's key
   (`createHelixOAuthLogin`; Python `create_helix_oauth_login`) and sends the browser back to HelixID. HelixID never
   sees a password and runs no end-user login of its own.
5. **The user allows the client** on HelixID's consent page, which names the client as an unverified app and shows
   where it will send the user back to. The user picks how long to allow it and which of the requested scopes.
6. **HelixID issues tokens.** The client gets a code, then an access token and a refresh token. Behind them HelixID
   keeps one Helix-held agent per client, user and service, and a grant signed by the user's own pairwise key.

The access token is an RFC 9068 JWT (`typ: at+jwt`, EdDSA, verified against `<HelixID>/oauth/jwks.json`):

| Claim | Value |
| --- | --- |
| `iss` | The HelixID API |
| `aud` | Your MCP server's URL (one audience) |
| `sub` | A hash of your service DID and your user id: never the user id itself |
| `act.sub` | The DID of the agent HelixID holds for this client and user |
| `scope` | What the user allowed |
| `client_id`, `helix_grant` | The client, and the grant the token rests on |

Access tokens live 10 minutes by default. Refresh tokens rotate on every use, and reusing an old one revokes the
family. A refresh is refused once the user withdraws the grant, the grant expires, or the agent is revoked. A revoked
agent gets a new DID the next time the user signs in.

The gate treats a HelixID OAuth caller as a **verified agent**: its principal carries the agent DID, the grant, and
`verifiedAgent: true`. It is not asked for a KYA-OS Card level, which applies to KYA-OS callers only. A HelixID OAuth
agent missing a scope gets an ordinary `insufficient_scope` 403 naming the scope; the client asks for it at the next
sign-in. It never gets the KYA-OS consent challenge.

## Your own keys, while clients move over

A service that already has API keys does not have to break its clients. The gate's `legacy` option takes your own check:

```typescript
helixMcpGate({
  resource, toolScopes,
  legacy: {
    headers: ['x-api-key'],                         // default ['authorization']
    validate: async ({ value }) => {                // undefined = not one of yours
      const key = await keys.find(value);
      return key && { principalId: key.accountId, scopes: key.scopes, label: key.name };
    },
  },
});
```

A key caller is identified (the owner you name, audited only as a keyed commitment, never the key) but is not a
verified agent. Scopes apply to it as to anyone. A key your validator does not know is `LEGACY_KEY_INVALID` (401). A key
in its own header (such as `x-api-key`) sent beside another credential is refused as ambiguous (`CREDENTIAL_CONFLICT`).

## "Credentials required": tools for verified agents only

Any tool can be moved to verified agents only, on its own or all at once:

```typescript
helixMcpGate({
  resource, toolScopes, legacy,
  oauth: helixOAuth({ helixUrl, resource }),
  tools: { refund_order: { credentialsRequired: true } },   // or credentialsRequired: true for every gated method
  upgrade: { message: 'Refunds need a verified agent: reconnect your app through HelixID.' },
});
```

A key caller or a third-party OAuth caller asking for such a tool gets a 401 that tells it how to upgrade:

```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="insufficient_user_authentication", error_description="Refunds need a verified agent: …",
                  resource_metadata="https://orders.example/.well-known/oauth-protected-resource/mcp", KyaOS …

{ "error": "insufficient_user_authentication", "error_description": "Refunds need a verified agent: …",
  "upgrade": { "message": "…", "url": "…", "authorization_servers": ["https://api.helixid.dev"] } }
```

An MCP client that follows `authorization_servers` signs in through HelixID OAuth and comes back as a verified agent.
The check runs after the scopes and before the Card level.

## Counting it: key-based against verified calls

Every decision about an identified caller is audited with how it got in
(`authorization.verificationCode: auth:kyaos`, `auth:helix-oauth`, `auth:oauth`, `auth:legacy`), and a refusal of a
"credentials required" tool has the reason `credentials_required`. On the hosted service, the console's **Audit** page
opens with an **MCP access** panel over your services' calls (`GET /v1/account/audit/access-summary`):

- the share of calls let through that came from verified agents;
- verified calls (KYA-OS and HelixID OAuth) against key-based calls, per hour or day;
- calls refused because a tool needs a verified agent;
- how many distinct verified agents called.

It shows how far your clients have moved, and when a key can be turned off.

## Where to go next

- [`@helixid/mcp-middleware`](../sdk/mcp.md#helixid-oauth-your-own-keys-and-credentials-required): options, the
  principal, errors and the 3.x migration.
- [Python SDK](../sdk/sdk-py.md#helixid-oauth-your-own-keys-and-credentials-required): the same in `helix_mcp_middleware`.
- [HTTP API](../sdk/http-api.md#oauth-authorization-server-for-mcp-clients): the authorization server's endpoints and
  resource registration.
- [Configuration](../self-hosting/configuration.md#oauth-authorization-server): the server's `HELIX_OAUTH_*` settings.
- The order-management samples in both SDKs run all of this from the environment (`HELIX_OAUTH_URL`,
  `LEGACY_API_KEYS`, `CREDENTIALS_REQUIRED_TOOLS`): see [MCP Integration](../integrations/mcp.md).
