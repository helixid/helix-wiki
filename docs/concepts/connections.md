---
id: connections
title: Connections
sidebar_label: Connections
sidebar_position: 8
description: How the hosted service lets an agent use a user's third-party account, such as GitHub, through a service visa the user approves and a fresh token on every use.
---

# Connections

A **connection** lets an agent use one of its user's accounts at a third-party API — GitHub, for example — on that user's behalf. The user connects the account for the agent once. After that, each time the agent needs the API it asks HelixID for a token, and HelixID decides again whether to give one.

The agent never sees HelixID's client secret and never stores the user's upstream token.

:::info[Hosted service only]
Connections run on the hosted service (`api.helixid.dev`). The open-source server (`helixid`) has no connection routes.
:::

## What a connection is

A connection ties together one agent, one user and one account at one **connector** (the third-party API). It rests on two things, and every use checks both:

- **A service visa the user approved.** When the user connects, HelixID issues a service visa (a grant, `DelegationCredential`) for the scopes the user allowed, signed with a key HelixID keeps for that user. It lasts 365 days by default.
- **The agent's base visas.** The agent's own account must have given it a base visa (a capability attestation, `CapabilityAttestationCredential`) for the matching scope. HelixID checks this when the connection starts, when the user approves, and on every token request. If the owner takes the scope away, the next token request is refused.

The user is named by the agent's own id for them (`userRef`); HelixID keeps no account for the user. One user can connect several accounts at one connector; a `label` tells them apart (default `default`). Asking for more later — write after read, another repository — adds a connection next to the earlier one.

## Connectors

Which connectors a deployment runs is listed at `GET /v1/connectors`, with each one's scopes in words and no secrets. A Helix operator adds and enables connectors on the console's **Operator** page. There are two kinds.

### The GitHub App connector (`github-app`)

HelixID owns one GitHub App. Connecting takes two steps at GitHub: the user signs in to GitHub, then installs HelixID's GitHub App on the repositories the agent asked for. HelixID keeps the installation.

The agent never gets a long-lived GitHub token. On every token request HelixID mints a fresh installation token narrowed to exactly the repositories and the one permission asked for, so GitHub itself refuses anything outside them: a read token cannot push. Installation tokens last an hour. HelixID keeps them sealed until then, so a disconnect can revoke them at GitHub.

Scopes name one repository each:

| Scope | Allows | The agent's base visa must allow |
| --- | --- | --- |
| `repo:read:<owner>/<repo>` | Read code in one repository (clone and fetch, no push) | `github:repo:read` or `github:repo:write` |
| `repo:write:<owner>/<repo>` | Read and push code in one repository | `github:repo:write` |

All repositories of one connection must belong to one GitHub account. One token carries one permission, so a single token request cannot ask for read and write together; a service visa for write covers a read request.

A scope the agent's base visas do not allow is refused with `403 capability_missing`: "This agent's base visa does not allow `<scope>`: its owner must give it `<needs>`".

### OAuth 2.0 connectors (`oauth2`)

Any OAuth 2.0 service can be added as a connector: an operator enters its endpoints, client and a catalogue of scopes with labels. For these, a token request returns the user's own upstream access token, which HelixID refreshes shortly before it expires. A scope `<s>` needs a base visa for the scope `<connector id>:<s>` — for example `google:openid`.

## What the user sees

The agent shows the user the link it was given. It opens HelixID's page **Connect your `<connector>` account**: it names the agent, lists each scope it asks for in words with the scope code, and says what was already allowed. The user presses **Continue** or **Decline**. There is nothing to untick on this page: the user approves the whole request or declines it.

**Continue** sends the user to the connector's own sign-in. For the GitHub App connector, HelixID then checks that the App's installation covers every repository asked for. When it does not yet, HelixID shows a page listing the missing repositories with a link to install or configure the App on GitHub ("Pick only these repositories"); the user comes back and presses **Continue** again.

## Using a connection from an agent

`@helixid/sdk-js` has `kyaos.connections`. Every call is a request the agent signs with its own DID key, and the token request is an RFC 8693 token exchange (`POST /v1/token`).

```typescript
import { kyaos } from '@helixid/sdk-js'

const connections = kyaos.connections.createConnectionsClient({
  helixUrl: 'https://api.helixid.dev',
  signer, // the agent's signer
})

const scope = kyaos.connections.repoScope('read', 'acme/website') // 'repo:read:acme/website'

const { connection, authorizationUrl } = await connections.connect({
  connector: 'github-app',
  scopes: [scope],
  userRef: 'user-42', // your own id for the user
})
// Show authorizationUrl to the user, then wait for them to finish.
await connections.waitUntilActive(connection.id)

// Each time the agent needs GitHub, ask again: never store the token.
const { accessToken } = await connections.getToken(
  { connector: 'github-app', userRef: 'user-42' },
  { scope: [scope] },
)
```

| Method | What it does |
| --- | --- |
| `connect({connector, scopes, userRef, label?})` | Starts a connection; returns `{connection, authorizationUrl, expiresAt}` |
| `status(connectionId)` | The connection's state: `pending`, `authorizing`, `active`, `denied`, `expired` or `revoked` |
| `list(userRef, {connector?})` | The user's live connections held by this agent, newest first |
| `waitUntilActive(connectionId, {timeoutMs?, intervalMs?})` | Waits until the user finished (default up to 10 minutes) |
| `getToken(target, {resource?, scope?, grant?})` | A token for one use. By connector and `userRef`, HelixID uses the newest connection whose service visa covers `scope` |
| `revoke(connectionId)` | Revokes one connection |
| `disconnect(target)` | Revokes one connection by id, or every active one at a connector for that user |

Refusals are thrown as `kyaos.connections.ConnectionFlowError`.

### Chat tools

`kyaos.connections.tools(client, { userRef })` gives the agent's model two tools, so a user can say "disconnect my GitHub" without the developer writing that path. They never throw for something HelixID refused: they return `{ok: false, error, message}`.

- **`list_connections`** — input `{connector?}`. Returns `{ok: true, connections: [{connector, label, account, status, scopes}]}`.
- **`disconnect_connection`** — input `{connector?, label?}`, both optional.
  - With no `connector`, it looks at the user's active connections. With exactly one connected account (one connector and label; a read and a later write service visa there count as one), it disconnects it. With several, it returns `{ok: false, error: 'connector_required', connections: [...]}` so the model can ask which one. With none, it returns `{ok: false, error: 'connection_not_found'}`.
  - On success it returns `{ok: true, disconnected: [...], upstreamRevoked}`. HelixID revokes the service visas and the upstream tokens.

The Python SDK has no connections client.

## Ending a connection

A connection ends when:

- the agent disconnects it (`revoke`, `disconnect`, or the `disconnect_connection` tool);
- the account that owns the agent revokes it on the console's **Connections** page;
- the service visa behind it is revoked, for example on the console;
- **the agent is revoked.** Revoking an agent (`POST /v1/agents/:did/revoke`) ends every connection it holds at once — the service visas, the upstream tokens HelixID keeps and any live GitHub installation tokens — not at its next token request. Each is audited as `delegation.revoked` with reason `agent_revoked`. See [Revoking an agent](./revocation.md#revoking-an-agent).

Each ending revokes the service visa, revokes the user's token at the upstream where the connector supports it, and for the GitHub App revokes every live installation token at GitHub.

## Where to see them

The console's **Connections** page lists every connection of the account's agents: the agent, the user, the linked account, the scopes, the status and when it was last used, with a **Revoke** button for each. The same list is `GET /v1/account/connections`, and `DELETE /v1/account/connections/:id` revokes one.
