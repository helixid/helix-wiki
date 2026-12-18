---
id: sdk-js
title: "@helixid/sdk-js"
sidebar_label: "@helixid/sdk-js"
sidebar_position: 1
description: The main HelixID SDK — signers, the per-request proof, the MCP client transport, consent, hand-offs, connections, own-key onboarding and HelixClient.
---

# `@helixid/sdk-js`

The main SDK. Install it in the agent, to sign each request, and in operator tooling. A service installs [`@helixid/mcp-middleware`](./mcp.md), which builds on this package.

```bash
npm install @helixid/sdk-js
```

This page describes `@helixid/sdk-js` 4.0.0. The package is ESM (`"type": "module"`). Coming from 3.x, see [Upgrading to 4.0.0](#upgrading-to-400).

:::note[The package is `@helixid/sdk-js`]
Not `@helixid/sdk`. Earlier planning documents used the shorter name; the published package is `@helixid/sdk-js`.
:::

## The model: the agent signs each request

An agent is its passport (its DID), its base visas (capability attestations, `CapabilityAttestationCredential`: one per scope, signed by the agent's account, the controller named in its DID document) and the service visas (grants, `DelegationCredential`) given to it. There is no identity credential. The base visas are published on the agent's Entity Card (`card.json`), which its DID document points to. The agent does not send them.

For each call, the agent signs a **request proof** with its key and puts it in the MCP request's `_meta["org.kya-os/request-proof"]`. When it acts for a user or another agent, the delegation chain rides next to it in `_meta["org.kya-os/delegation-chain"]`. The service verifies both in its own process and reads the agent's card itself. There is no per-call request to HelixID.

| Step | Export |
| --- | --- |
| Build a signer for a Helix-held key | `HelixCustodialSigner` |
| Build a signer for the agent's own key | `EnvSigner` (`EnvSigner.fromEnv()`), or `kyaos.EnvSigner` |
| Connect the official MCP client, signing every call | `helixTransport(url)` |
| Sign one request yourself | `kyaos.withRequestProof(call, signer, { audience, chain? })` |
| Act for a user (consent) | `kyaos.consent.callWithConsent()` |
| Hand work to another agent | `kyaos.handOff()` |
| Use a user's upstream account (GitHub) | `kyaos.connections.createConnectionsClient()` |
| Find agents, check a service | `kyaos.registry.createRegistryClient()` |
| Enroll an agent that holds its own key | `helixInit()` (what `helix init` runs); `activateAgent()` to check its own-domain documents now |

## Environment variables

The signers read the agent's identity from the environment, so no DID needs to be in code.

| Variable | Read by | Meaning |
| --- | --- | --- |
| `HELIX_AGENT_DID` | `HelixCustodialSigner`, both `EnvSigner` classes, `helixTransport` | The agent's DID. Used when no `did` option is passed. Must start with `did:`. |
| `HELIX_API_KEY` | `HelixCustodialSigner`, `helixTransport` | The agent's API key, for a key Helix holds. Used when no `apiKey` (or `adminApiKey`) is passed. |
| `HELIX_API_URL` | `HelixCustodialSigner` | Where the Helix-held key signs. Default `https://api.helixid.dev`. |
| `HELIX_SIGNING_KEY` | both `EnvSigner` classes, `helixTransport` | The agent's own Ed25519 private key (raw 32-byte hex or PKCS8 seed hex). The name can be changed with `envVar`. |
| `HELIX_OUTBOUND_DEVELOPMENT` | Entity Card fetches | `1` lets outbound fetches reach loopback hosts, for a local own-hosting test. Never set it in production. |

`HelixClient` reads no environment variables. There is no `HELIX_AGENT_KID` (the key id is found in the DID document) and no `TARGET_SERVICE` (the service DID is read from its `/.well-known/mcp`).

## Signers

A signer is whatever holds the agent's key, or reaches it. Everything that signs takes a `Signer` (`{ did, kid, sign(data) }`), so application code is the same for both kinds. Only the line that builds the signer differs.

### `HelixCustodialSigner` — Helix-held key (default)

HelixID keeps the key. The signer holds no key: each `sign()` calls `POST /v1/agents/{did}/sign` (or `/v1/services/…`, `/v1/owners/…` for other subjects) and checks that a 64-byte signature with the expected `kid` comes back.

```typescript
import { HelixCustodialSigner } from '@helixid/sdk-js'

// Reads HELIX_AGENT_DID and HELIX_API_KEY; signs at https://api.helixid.dev.
const signer = new HelixCustodialSigner()
```

| Option | Default |
| --- | --- |
| `did` | `HELIX_AGENT_DID` from `env`. |
| `apiKey` | `HELIX_API_KEY` from `env`, unless `adminApiKey` or `client` is given. The constructor throws when there is no key. A key is tied to one agent: it can only sign for that agent. |
| `adminApiKey` | None. Self-hosted server: the admin key, in place of `apiKey`. |
| `apiUrl` | `HELIX_API_URL` from `env`, else `https://api.helixid.dev`. |
| `kid` | `key-1` (for a `did:key`, its multibase value). Accepts `key-1`, `#key-1` or `<did>#key-1`. |
| `subject` | `agent`. Also `service` or `owner`. |
| `env` | `process.env`. Where the variables above are read. |
| `fetch`, `client` | A custom fetch, or an existing `HelixCustodyClient` instead of the connection options. |

### `EnvSigner` — own key

The agent holds its key. The signer reads it from an environment variable at each signature and never keeps it, so logging the signer shows only the DID and `kid`.

There are two classes with this name:

| Class | Import | Difference |
| --- | --- | --- |
| `EnvSigner` (top level) | `import { EnvSigner } from '@helixid/sdk-js'` | Has `static async fromEnv()`: works out the public key from `HELIX_SIGNING_KEY`, reads the agent's published DID document once and takes the `kid` of the matching key. Throws when the document cannot be read or has no matching key. Use this one. |
| `kyaos.EnvSigner` | `import { kyaos } from '@helixid/sdk-js'` | Same constructor options, no `fromEnv`. Adds a `verificationMethodId` getter (`<did>#<kid>`). |

```typescript
import { EnvSigner } from '@helixid/sdk-js'

// Reads HELIX_AGENT_DID and HELIX_SIGNING_KEY, and finds the key's id in the DID document.
const signer = await EnvSigner.fromEnv()
```

| Option | Default |
| --- | --- |
| `did` | `HELIX_AGENT_DID` from `env`. |
| `kid` | `key-1` (for a `did:key`, its multibase value). Not taken by `fromEnv`, which looks it up. |
| `envVar` | `HELIX_SIGNING_KEY`. The variable that holds the private key. |
| `env` | `process.env`. |

Both have `publicKeyHex()`. `fromEnv` also takes `resolveDid`.

`helix init` writes `HELIX_AGENT_DID` and `HELIX_SIGNING_KEY` to `signing-key.env` in the output directory. See [`@helixid/cli`](./cli.md#onboarding-an-agent-that-holds-its-own-key).

## The signing transport for the MCP client

`helixTransport(url, options?)` returns a transport for the official MCP client (`@modelcontextprotocol/sdk`). An agent written in code connects through it and writes nothing else for HelixID.

```typescript
import { Client } from '@modelcontextprotocol/sdk/client/index.js'
import { helixTransport } from '@helixid/sdk-js'

const client = new Client({ name: 'travel-agent', version: '1.0.0' })
await client.connect(helixTransport('https://orders.example/mcp', { appUserId: 'ada' }))
const result = await client.callTool({ name: 'lookup_order', arguments: { orderId: 'o-1' } })
```

- **Signer.** Default from the environment: `HELIX_SIGNING_KEY` set → `EnvSigner.fromEnv()`; else `HELIX_API_KEY` set → `HelixCustodialSigner`; else it throws. Both need `HELIX_AGENT_DID`.
- **Service DID.** Read from the service's `/.well-known/mcp`, which the gate serves. Pass `serviceDid` to skip that.
- **Signed answers.** When the service's `/.well-known/mcp` says it signs its answers, each answer's response proof is checked. An answer whose signature does not hold is a JSON-RPC error (code `-32603`), never handed to the client. `requireSignedAnswers` overrides the default.
- **Consent.** Handled inside, with `callWithConsent`. When the user must approve, the call returns a normal tool result (`isError: false`) whose text asks the user to open the link, approve, and ask again, and whose `structuredContent` is `{ authorizationRequired: true, authorizationUrl, scopes, expiresAt }`. The next call carries the service visa.
- **Wire.** MCP Streamable HTTP: one POST per message, JSON or event-stream answers, the session id carried on.

| Option | Purpose |
| --- | --- |
| `signer` | The agent's signer. Default from the environment, as above. |
| `serviceDid` | The service's DID, when known. |
| `appUserId` | Your app's own id for the user the agent acts for. Needed once a service asks for consent; without it the call fails with `for_user_required`. `user` is its earlier name and still works. |
| `grants` | A `ConsentGrants` store. Default one per signer. |
| `onAuthorizationRequired` | Called with the consent link, besides the tool result that carries it. |
| `requireSignedAnswers` | Whether answers must carry a valid response proof. Default: what `/.well-known/mcp` says. |
| `resolveDid` | DID resolver. Default the built-in `did:key` and `did:web` resolver. |
| `env`, `headers`, `fetch`, `clock` | Where variables are read, extra headers on every request (an OAuth bearer token, say), a custom fetch, a clock. |

Frameworks that only take a URL cannot use it: they never hand over a transport.

## The request proof

For code that builds its own requests:

```typescript
import { kyaos } from '@helixid/sdk-js'

const request = await kyaos.withRequestProof(
  { name: 'lookup_order', arguments: { orderId: 'ORD-1001' } },
  signer,
  { audience: 'did:web:orders.example.com' },
)

await fetch('https://orders.example.com/mcp', {
  method: 'POST',
  headers: { 'content-type': 'application/json', accept: 'application/json, text/event-stream' },
  body: JSON.stringify({ jsonrpc: '2.0', id: 1, ...request }),
})
```

`withRequestProof` takes a tool call (`{ name, arguments }`) or a JSON-RPC request (`{ method, params }`) and returns `{ method, params }`. The proof (`org.kya-os/proof.v1`) is at `params._meta["org.kya-os/request-proof"]`; with `chain` set, the chain is at `params._meta["org.kya-os/delegation-chain"]`. Other `_meta` members are kept. `_meta` is not covered by the request hash.

| Option | Purpose |
| --- | --- |
| `audience` | The service's DID. Required, and must be a DID. The proof is valid at that service only. |
| `chain` | The service visas the agent acts under: the delegation chain, root to leaf. At most 10 service visas, each with an `eddsa-jcs-2022` Data Integrity proof. Leave it out when the agent acts on its own base visas. |
| `cnfJkt` | The thumbprint of a key an access token is bound to, when the service uses one. |
| `ttlSeconds` | 1 to 60. Default 60. |
| `nonce`, `now` | Override the generated nonce and the clock. |

A proof is bound to one request body and one service, carries a nonce and lives 60 seconds at most. Sign a fresh one for every call; the verifier refuses a proof it has already seen.

`kyaos.mintRequestProof(call, signer, options)` returns the proof alone. `kyaos.attachChain(hops)` returns the `_meta` member that carries a chain. `kyaos.requestHashContentDigest(call)` returns the request hash as `sha-256=:<base64>:`.

## Acting for a user: `kyaos.consent`

A service that needs a user's consent answers the call with `needs_authorization`: a link to the service's own login and consent page, and a single-use resume token. The service signs its user in and sends them to Helix's consent page with a consent pass. The user picks how long to allow the agent for and which of the requested scopes to keep, and signs one service visa with their own key. A service visa is never renewed: when it ends, or the user withdraws it, the user is asked again.

`callWithConsent` runs the whole loop for the agent.

```typescript
const result = await kyaos.consent.callWithConsent(
  { name: 'place_order', arguments: { item: 'tea' } },
  {
    signer,
    serviceDid: 'did:web:orders.example.com',
    send,          // sends one signed tools/call and resolves the JSON-RPC result; throws with `status` on a refusal
    resolveDid,    // resolves the service's DID document
    appUserId: 'ada', // your app's own id for the user
    onAuthorizationRequired: ({ authorizationUrl }) => console.log(`Open ${authorizationUrl} to allow this`),
  },
)
// { status: 'ok', response, grant? } or, with waitForUser: false,
// { status: 'authorization_required', authorizationUrl, scopes, expiresAt, message }
```

What it does:

1. Signs the call with `withRequestProof`, carrying the service visa it holds for this user and service, if any. A 401 or 403 with a held service visa drops the service visa and retries without it.
2. On `needs_authorization`, it needs `appUserId` (else `ConsentFlowError` `for_user_required`, before anything else). It checks the service's response proof, and checks that the Helix the challenge names is one the service's DID document names (a `HelixIdService` entry), or the host of the service's DID (`helix_url_mismatch` otherwise).
3. Looks for a live service visa the user already gave, filed at Helix under `appUserId`. After a restart, this is how a service visa comes back, with no new prompt.
4. Otherwise calls `onAuthorizationRequired` once, waits for the user (unless `waitForUser: false`), and sends the call again with the service visa.

| Option | Default |
| --- | --- |
| `signer`, `serviceDid`, `send`, `resolveDid` | Required. |
| `appUserId` | None. Your app's own id for the user. Required once the service asks for consent. A service visa filed under another id, or none, is never used for this user. `forUser` and `user` are its earlier names and still work; given with a different value, the call is refused with `app_user_id_conflict`. |
| `grants` | A `ConsentGrants` store kept per signer. |
| `onAuthorizationRequired` | None. |
| `waitForUser` | `true`. `false` returns `authorization_required` at once; the next call picks the service visa up. |
| `timeoutMs` | 300,000. |
| `intervalMs`, `fetch`, `sleep`, `clock` | Polling interval and test seams. |

`ConsentGrants` is the in-memory cache of service visas, per service and user (`get`, `put`, `drop`, `pending`, `setPending`). It writes nothing to disk; expired service visas are forgotten.

Other agent-side helpers:

| Export | Purpose |
| --- | --- |
| `findConsentGrants({ signer, agentDid, serviceDid, authorizationUrl? \| helixUrl + serviceUserId })` | `POST /v1/consent/grants`, signed by the agent: the user's live service visas to this agent at that service, newest first. Each is checked like a new service visa; one that fails is left out. |
| `findFiledConsentGrants`, `findChallengeConsent`, `awaitChallengeConsent`, `awaitConsentHop`, `fetchConsentResult` | The lookups and waits `callWithConsent` uses. |
| `listConsentGrants(options)` | An agent lists the service visas given to it (all, at one service, or for one user there); a service lists the service visas one of its users gave. |
| `verifyConsentHop`, `verifyServiceHelix` | Check a service visa, and check a service's Helix against its DID document. |
| `withdrawConsent({ helixUrl, signer, consentId })` | Withdraw a service visa. The service or the agent the service visa was given to may sign it. Withdrawal revokes the service visa. |

Service-side helpers (the gate uses them through `createServiceLoginConsent`): `createConsentRequest` (`POST /v1/consent/requests`), `signConsentPass` (a pass lives 120 s at most), `consentPageUrl`, `unsignedRootGrant`.

For HelixID OAuth sign-in ([MCP Access](../concepts/mcp-access.md)), the service's login page signs a login assertion with `signOAuthLoginAssertion({ helixUrl, signer, authorizationId, serviceUserId })` (typ `helix-oauth-login+jwt`, 120 s at most) and sends the browser to `oauthLoginUrl(helixUrl, assertion)`. `createHelixOAuthLogin` in [`@helixid/mcp-middleware`](./mcp.md#helixid-oauth) wraps both.

Errors are `ConsentFlowError` (code `CONSENT_FLOW_FAILED`) with a `reason`: `consent_request_refused`, `consent_hop_invalid`, `consent_not_approved`, `consent_timeout`, `consent_lookup_refused`, `consent_withdrawal_refused`, `consent_url_invalid`, `consent_unreachable`, `helix_url_mismatch`, `for_user_required`, `app_user_id_conflict`; `helixCode` when Helix gave one; and `fixUrl` when Helix sent a link to the console page that fixes it.

The consent lookups still send the id to Helix under its earlier name, `forUser`, which every Helix reads. Nothing changes for you.

### Lower-level `needs_authorization` helpers

`kyaos.handleNeedsAuthorization(response, serviceDid, resolveDid, { request })` checks the service's response proof and that its outcome is `needs_authorization`, before the link is shown to anyone. The challenge is `{ error: 'needs_authorization', message, authorizationUrl, resumeToken, expiresAt, scopes, display?, helixConsent? }`. `kyaos.withResume(params, resumeToken, credential)` adds the `_kyaos_resume` and `_kyaos_delegation` arguments, and `kyaos.retryWithResume()` sends the retry. A bad challenge throws `NeedsAuthorizationError` (`challenge_missing`, `challenge_malformed`, `challenge_outcome_mismatch`, `authorization_url_invalid`, `challenge_expired`).

## Handing work to another agent: `kyaos.handOff`

An agent can start a chain itself, or pass on a chain it holds (a user's consent), by signing a service visa for another agent with its own signer. Helix signs nothing.

```typescript
const { link, chain } = await kyaos.handOff({
  helixUrl: 'https://api.helixid.dev',
  signer,
  invoker: 'did:web:api.helixid.dev:agents:…', // the agent the work goes to
  scopes: ['orders:read'],
  serviceDid: 'did:web:orders.example.com',   // required when there is no `chain`
})
// The receiving agent sends `chain` with withRequestProof({ chain }).
```

It checks delegation depth first, from the `maxDelegationDepth` in the base visas on the cards of the signer and of every agent that signed a service visa in `chain`, and signs nothing that would go too deep. Then it takes a revocation entry on the agent's own status list, signs the service visa, signs its own list when it holds its own key, and sends Helix a copy of the service visa to keep. The service checks the depth again when the call arrives; that check is the one that counts.

| Option | Purpose |
| --- | --- |
| `helixUrl`, `signer`, `invoker`, `scopes` | Required. `scopes` can never exceed what the agent holds or the chain allows. |
| `chain` | The chain the agent holds, root first, to pass on. Its last service visa must have been given to the signer. Omitted: a hand-off of the agent's own. |
| `serviceDid` | Required when there is no `chain`. |
| `validUntil` | Default the end of the parent service visa, or one hour for a hand-off of its own. |
| `caveats` | Optional caveats on the service visa. |
| `signOwnList` | Default: true for any signer except `HelixCustodialSigner`. |
| `checkDepth` | Default `true`. `false` leaves the check to the service. |
| `resolveCard`, `fetch`, `now` | Test seams. |

A refusal throws `HandOffError` with `step` (`depth`, `entry`, `list` or `copy`) and `status`. `kyaos.cardDepthLimit(card, did)` reads an agent's limit from its card.

For code that signs service visas itself: `kyaos.buildDelegationHop(input, signer)` signs one service visa with `eddsa-jcs-2022`, and `kyaos.firstLinkInput(input, agentDid)` fills in a first service visa (`parentCapability` = `invocationTarget`, `onBehalfOf` = the agent, `issuerType: 'agent'`).

## Upstream accounts: `kyaos.connections`

On the hosted service, an agent can link its user's upstream account (GitHub first) through Helix, and ask Helix for a token each time it needs the upstream API (for GitHub, a fresh installation token narrowed to the repositories asked for). Only an agent is needed: no service, no service API key and no gate. Every call to Helix is a JWS the agent signs with its DID key. The token comes from an RFC 8693 token exchange; the agent never holds Helix's client secret and should not store the upstream token. How connections work, what the user sees, and the console side are in [Connections](../concepts/connections.md).

```typescript
const connections = kyaos.connections.createConnectionsClient({ helixUrl: 'https://api.helixid.dev', signer })
const scope = kyaos.connections.repoScope('read', 'acme/web')

const started = await connections.connect({ connector: 'github-app', scopes: [scope], appUserId: 'u_42' })
if (started.outcome !== 'already_connected') console.log(`Open ${started.authorizationUrl}`)
const connection = await connections.waitUntilActive(started)

const { accessToken } = await connections.getToken({ connection: connection.id }, { scope: [scope] })
```

`appUserId` is your app's own id for the person. Helix doesn't create an account for them, it only remembers which GitHub account they linked. `userRef` is its earlier name and still works; given with a different value, the call is refused before anything is sent (`connection_refused`, `helixCode` `invalid_request`). The SDK signs `userRef` with the same value next to `appUserId`, and reads an answer with no `outcome` as `link_created`, so connect, `getToken`, `list` and `disconnect` still work with a Helix server from before `appUserId`.

GitHub is the `github-app` connector: Helix's GitHub App, with per-repository scopes `<kind>:<level>:<owner>/<repo>`. `CONNECTOR_RESOURCES` has `github-app` only, with the resource `https://api.github.com`.

- `githubScope(kind, level, 'owner/repo')` builds one: `repo` (read or write), `pulls` (read or write), `issues` (read or write), `checks` (read) or `workflows` (write). Any other kind or level, or a repository that is not `owner/repo`, throws `ConnectionFlowError` with `helixCode` `invalid_scope`. The types are `GitHubScopeKind`, `GitHubScopeLevel` and `GitHubScopeLevels`; `GITHUB_SCOPE_LEVELS` maps each kind to its levels.
- `repoScope(level, 'owner/repo')` still works, and is `githubScope('repo', ...)`.
- `describeScope(scope)` says a scope in words, as the consent page does ("Open and update pull requests in acme/api"); `scopesInWords(scopes)` says several, joined with "; ".

What each scope lets the token do, and the base visas it needs, are in [Connections](../concepts/connections.md#what-an-agent-can-ask-for). `githubScope`, `describeScope`, `scopesInWords`, `missingScopes`, `replaces` and the tool's `extras` come in the minor release after 4.0.0. They need a Helix server with GitHub permissions; an older one refuses the new kinds and sends no replacement fields.

| Method | What it does |
| --- | --- |
| `connect({ connector, scopes, appUserId, label?, returnUrl? })` | `POST /v1/connections`. Returns a `ConnectResult` by `outcome`: `{ outcome: 'link_created' \| 'link_reused', connection, authorizationUrl, expiresAt, missingScopes?, replaces? }` or `{ outcome: 'already_connected', connection }`, with no link. `missingScopes` and `replaces` are set when the link [replaces](../concepts/connections.md#asking-for-more-than-the-connection-covers) a connection that does not cover everything asked. `ConnectOutcomes` names the three. `label` defaults to `default`. `returnUrl` must be one of the agent's allowed return URLs. |
| `status(connectionId)` | `GET /v1/connections/:id`. |
| `list(appUserId, { connector?, userRef? })` | `GET /v1/connections`. The person's live connections held by this agent (active or still being linked), newest first. `list(undefined, { userRef })` takes the earlier name. |
| `waitUntilActive(connectResult \| connectionId, { timeoutMs?, intervalMs? })` | Polls until active. Given `connect`'s result, it returns at once for `already_connected`. Defaults 600,000 ms and 2,000 ms. Throws `connection_not_active` (denied, expired, revoked) or `connection_timeout`. |
| `getToken(target, { scope, resource?, grant? })` | `POST /v1/token`. `scope` is required, for example `[repoScope('read', 'acme/api')]`: left out, empty or with a blank entry, it throws `scope_required` ("Name the scope, e.g. repo:read:owner/repo") and sends nothing. `target` is `{ connection }` or `{ connector, appUserId, label? }`; by connector, Helix uses the newest connection whose service visa covers `scope`. With `{ connection }` and no `resource`, Helix uses the connection's connector's own. A token answer with no access token throws `connection_refused` (502). |
| `revoke(connectionId)` | `DELETE /v1/connections/:id`. |
| `disconnect(target)` | By id, the same as `revoke`. By `{ connector, appUserId, label? }`, `DELETE /v1/connections`: revokes every active connection there (each service visa and its upstream tokens). Helix answers `connection_not_found` when nothing active matches. |
| `gitEnv(token)` | The environment for one `git` or `gh` command: a per-command `http.https://github.com/.extraheader` (`GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_0`, `GIT_CONFIG_VALUE_0`), `GIT_TERMINAL_PROMPT=0` and `GH_TOKEN`. The token never goes in a URL or `.git/config`. Merged over an environment that already sets those `GIT_CONFIG_*` variables, it replaces them. `GIT_EXTRAHEADER_KEY` is the config key it sets. See [Use the token with `git` and `gh`](../concepts/connections.md#use-the-token-with-git-and-gh). |

A connection's `status` is `pending`, `authorizing`, `active`, `denied`, `expired` or `revoked`. A `Connection` carries `appUserId` (and `userRef`, the same value).

Errors are `kyaos.connections.ConnectionFlowError` (code `CONNECTION_FLOW_FAILED`) with a `reason` (`connection_refused`, `connection_not_active`, `connection_timeout`, `connection_unreachable`, `connection_resource_required`, `scope_required`), `helixCode` when Helix gave one, and `fixUrl` when Helix sent a link to the page that fixes it (from `error.fixUrl`, or the token endpoint's `error_uri`). That page is in the console, except for `upstream_permission_missing` (HTTP 403), where it is the GitHub App's installation settings on GitHub. See [Refusals and fix links](../concepts/connections.md#refusals-and-fix-links).

`gitEnv` is unchanged. `gh pr create` needs a token with `pulls:write`, plus `repo:write` to push the branch: see [Open a pull request](../concepts/connections.md#open-a-pull-request).

### Chat tools: `list_connections`, `disconnect_connection`, `request_connection`

`kyaos.connections.tools(client, { appUserId })` returns three tools for the agent's model, in this order, each `{ name, description, inputSchema, execute }`. The shape maps onto MCP, Anthropic, OpenAI or LangChain tools. `execute` never throws for a Helix refusal: it returns `{ ok: false, error, message, fixUrl? }`.

| Tool | Input | Result |
| --- | --- | --- |
| `list_connections` | `{ connector? }` | `{ ok: true, connections: [{ connector, label, account, status, scopes }] }` |
| `disconnect_connection` | `{ connector?, label? }`, both optional | `{ ok: true, disconnected: [...], upstreamRevoked }` |
| `request_connection` | `{ repository: 'owner/repo', access: 'read' \| 'write', extras?: [...] }`; `repository` and `access` required | `{ ok: true, status: 'link', authorizationUrl, expiresAt, connectionId }` (a new or reused link, with `missingScopes` and `message` when it replaces the user's connection) or `{ ok: true, status: 'already_connected', connectionId }`. Never a token. |

`request_connection` calls `connect` for `github-app` with the tools' `appUserId`. `extras` adds scopes in the same repository: `pulls` (`pulls:write`), `issues:read`, `issues:write`, `checks` (`checks:read`) and `workflows` (`workflows:write`, only with `access: 'write'`). Repeats are dropped. An unknown extra, both issues levels, or `workflows` with `access: 'read'` comes back as `{ ok: false, error: 'invalid_request', message }` before anything is sent. When the link replaces the user's connection, `missingScopes` lists what it lacks (`[]` when Helix didn't say) and `message` says it in words: "The current connection does not cover: open and update pull requests in acme/api. Show the user this link to approve; the old connection is replaced when they do." `ConnectionTool.inputSchema` properties can now be a list of strings (`ConnectionToolProperty`).

Its description tells the model to ask for write only when it needs to push, and when to ask for each extra (`pulls` to open a pull request, `issues:read` or `issues:write` for issues, `checks` for CI results, `workflows` with write to change workflow files); on `link`, to show `authorizationUrl` to the user, ask them to open it, approve on Helix and sign in at GitHub, and wait until they say they are done (the link stops working at `expiresAt`); on `already_connected`, to carry on.

`disconnect_connection` with no `connector` looks at the user's active connections:

- Exactly one connected account (one connector and label; a read service visa and a later write service visa there count as one): it disconnects it.
- Several: `{ ok: false, error: 'connector_required', message, connections: [...] }`, so the model can ask which one.
- None: `{ ok: false, error: 'connection_not_found' }`.

## Finding agents and checking a service: `kyaos.registry`

```typescript
const registry = kyaos.registry.createRegistryClient()
const [agent] = await registry.findAgents('travel')
const { serviceDid, toolsUrl } = await registry.resolve('https://air.example.com')
```

| Export | Purpose |
| --- | --- |
| `createRegistryClient({ fetch?, resolveDid? })` | `findAgents(q)` and `lookup(agentDid)` search the Helix agent registry at `https://api.helixid.dev/agent/registry`. `resolve(url, { expectedDid? })` reads the service's `/.well-known/mcp` and checks its DID document can be fetched. |
| `publish({ signer, helixUrl? })` | A discoverable agent that holds its own key registers itself, signed with its key. `helixUrl` defaults to its `did:web` host. A Helix-held agent's deployment does this for it. |

Agents are listed when "Make discoverable" is on (the default). Being listed gates no access. Services are not listed anywhere: an agent gets a service's URL from its user or its configuration. Errors are `RegistryError` (`no_helix_link`, `fetch_failed`, `registry_error`, `no_url`, `did_unresolvable`, `did_mismatch`, `publish_refused`).

`kyaos.fetchWellKnownMcp(origin)` reads a service's `/.well-known/mcp` on its own.

## Own-key onboarding

`helixInit(options)` generates the agent's key on this host and registers only its public half. It writes `did.json`, `card.json`, `signing-key.env` and `helix-agent.json` to `outDir`. `helixInit` is what [`helix init`](./cli.md#onboarding-an-agent-that-holds-its-own-key) runs, for hosts that would rather call a function than a CLI. `activateAgent(options)` calls `POST /v1/agents/:did/activate`: HelixID checks the documents you published on your own domain and activates the agent. You only need it to check at a time you choose. HelixID also checks by itself in the background, and the console has **Check now**: see [Hosting the documents on your own domain](./cli.md#hosting-the-documents-on-your-own-domain).

| `helixInit` option | Default |
| --- | --- |
| `apiUrl`, `enrollmentToken`, `outDir` | Required. |
| `did` | None. Own hosting: the `did:web` you expect; refused if Helix recorded another. |
| `kid` | The one Helix proposes (`key-1`). |
| `activate` | `true`. Own hosting: check the documents resolve, then activate. |
| `envVar` | `HELIX_SIGNING_KEY`. |

Also exported: `checkOwnHosting`, `changeToSelfCustody` (what `helix custody take` runs), `rotateKey`, `reissueHop`, `rotationProof`, and `HelixCustodyClient` (the custody routes under `/v1/agents`, `/v1/services`, `/v1/owners`). The whole module is also available as the `custody` namespace.

## Verifying

A service does not call this package directly. It uses the gate in [`@helixid/mcp-middleware`](./mcp.md), which runs the verifier in the service's own process. `createLocalVerifier` lives there, not here.

The verifier itself is `kyaos.verifier.verify(input, seams, options)`. It resolves the agent's DID document and card, and checks the proof, the base visas, the chain and revocation status. Its own option defaults are stricter than the gate's: `allowOwnAuthority` and `requireLinkOrigin` default to `false` here, `true` in `createLocalVerifier`. `POST /v1/verify` on the API runs the same verifier for callers that want HelixID to do it.

`kyaos.verifyResponseProof()` checks a service's signed answer (`_meta["org.kya-os/response-proof"]`).

## `HelixClient`

`HelixClient` is a typed client for the HelixID API's management routes.

```typescript
import { HelixClient } from '@helixid/sdk-js'

// Self-hosted server: the admin key the server was started with.
const client = new HelixClient(process.env.HELIX_API_URL!, {
  adminApiKey: process.env.HELIX_ADMIN_API_KEY!,
})
```

### Constructor forms

| Form | Use |
| --- | --- |
| `new HelixClient(apiUrl)` | No credential. Enough for routes that need none, such as `resolveDID`. |
| `new HelixClient(apiUrl, { adminApiKey })` | Self-hosted server. The key is sent as the `x-admin-api-key` header on every call. |
| `new HelixClient({ apiKey })` | An API key for the hosted HelixID API, sent as `Authorization: Bearer <apiKey>`. No URL is needed; the client uses `https://api.helixid.dev`. A hosted API key authorizes none of the management methods below (they answer `403 API_KEY_NOT_ALLOWED`); only the routes that need no key work, such as `resolveDID`, `getVC`, `checkVCStatus` and `getStatusList`. |
| `new HelixClient(apiUrl, { apiKey })` | The same, against a URL you name. An explicit URL always wins. |
| `new HelixClient()` | No API configured. Every API-backed method throws (`SDKOnlyModeNoAPIError` for most). Only the local primitives are usable. |

:::caution[`{ adminApiKey }` alone does not select a server]
Only `apiKey` supplies a default URL. `new HelixClient({ adminApiKey })` with no URL has no API configured and its calls throw. Environment variables are not read by the constructor: pass the URL yourself.
:::

An API key is tied to one agent or one service. An agent's key signs for that agent (and may move its own key); a service's key signs for that service and writes its audit. Neither manages anything else.

### Methods

| Method | Purpose |
| --- | --- |
| `createDID({ subjectType, domains? })` | Generate a keypair locally and register the public key with `POST /v1/dids`. `subjectType` is `agent` or `user`. Returns `{ did, keyPair, didDocument, hederaTransactionId }`. Not how agents are created. |
| `resolveDID(did, { live? })` | Resolve a DID through the API. Returns `{ did, didDocument, source }`. |
| `addServiceEndpoint(did, endpoint)` / `removeServiceEndpoint(did, endpointId)` | Add or remove a DID service endpoint. |
| `deactivateDID(did, reason)` | Deactivate a DID. |
| `createService({ serviceName, displayName, verifiedDomain, apiEndpoint? })` | Sends `POST /v1/services` with `serviceName`, `displayName` and `verifiedDomain`. **Does not work against core 6.x:** the route needs `name`, `domain` and `requiredScopes`, and answers `400 VALIDATION_ERROR`. Call the route directly with `{ name, domain, requiredScopes }` (see [HTTP API](./http-api.md)). Hosted accounts enroll services in the console. |
| `issueVC(options)` | Have the server's issuer sign a credential (`POST /v1/vcs`). `expiresInSeconds` defaults to 90 days. |
| `getVC(vcId)` | Fetch a credential. |
| `listVCs({ subjectDid?, status?, limit? })` | List credential summaries. |
| `revokeVC(vcId)` | Revoke a credential (no cascade). |
| `renewVC(vcId, { privilegeScopes?, expiresInSeconds? })` | Renew a credential. The server renews only user credentials; base visas and service visas are refused. |
| `registerVC(vc)` | Register a credential that was signed outside the server, so the server holds it and can list and revoke it. Returns `{ vcId, alreadyRegistered }`. |
| `checkVCStatus(vc)` | Return `active`, `revoked` or `expired`. |
| `getStatusList(listId)` | Fetch a status list credential. |
| `createStatusList({ listId?, length? })` | Create a status list credential. |
| `getAuditLog({ eventType?, family?, since?, cursor?, limit? })` | Read the audit log, one page at a time: `{ items, nextCursor }`. |
| `onboardAgent(enrollmentToken, domains = [])` | The legacy enrollment route, `POST /v1/onboard`: the server generates and holds the key. Returns `{ agentDid, vcId }`. Create agents in the console, or with `helix init`, instead. |
| `requestUserChallenge(userDid)` / `verifyUserChallenge(challengeId, signature)` | Request and answer a user-verification challenge. |
| `fetchSessionPublicKey()` / `verifySessionToken(token, publicKeyHex)` | Fetch the API's session public key, and verify a session token against it. |

On a self-hosted server, everything that writes or lists needs the admin key.

Service visas have no `HelixClient` method. A chain starts at user consent (`kyaos.consent`) or with a hand-off the agent signs itself (`kyaos.handOff`). See [Delegation & Service Visas](../concepts/delegation.md).

## Document size limit

Documents that come from outside are refused for their size alone, before they are validated: Entity Cards, credentials, delegation and consent hops, status lists, compact JWS, session JWTs and audit events. The limit is 1 MiB by default (`DEFAULT_MAX_DOCUMENT_BYTES`). A hosted card is about 3 KB and a status list about 1 KB.

| Export | Purpose |
| --- | --- |
| `setMaxDocumentBytes(bytes)` | Change the limit for the process. `undefined` restores the default. |
| `getMaxDocumentBytes()` | The limit in force. |
| `isDocumentTooLarge(value)` | Whether a document is over it. |

The status list readers, `kyaos.verifier.createStatusListFetcher` and `validateJsonSchema` also take `maxDocumentBytes` for one call. An oversized document is refused with the refusal its kind already had: `card_malformed`, `delegation_malformed`, `status_list_malformed`, `jws_malformed`, an `InvalidJWTError`, or an audit issue. There are no new verifier reason codes.

Where the SDK fetches a document itself (`createStatusListFetcher`, Entity Card and DID document resolution, the did:web resolver, the hand-off's card read), it measures the raw body before parsing it: a declared `content-length` over the limit is refused before the body is read, and a streamed body is read only up to the limit. An oversized card or DID document is `card_unavailable` or `did_document_unavailable`, and a did:web document resolves to `null`. A fetch you pass in that answers with `text()` or a streamed `body`, as `fetch` does, is measured the same way; one with only `json()` is measured once parsed.

## Sessions, resolver, errors

| Export | Purpose |
| --- | --- |
| `new SessionManager({ secret, ttl })` | Issue and verify your own HMAC session tokens. See below. |
| `verifyJWT(token, publicKeyHex)` | Verify an EdDSA session token locally, given the public key. |
| `new HelixDidResolver({ baseUrl }).resolve(did, { live? })` | Resolve a DID via the HelixID API into a DID Resolution result. |
| `mapApiError(body)` | Convert an API error body into a typed `HelixError`. `HelixClient` does this for you. |

The package re-exports the `HelixError` classes and the `ErrorCodes` catalog, so `error.code` can be matched against the same codes the API returns. Every `HelixError` has `code`, `httpStatus` and `details`. The KYA-OS errors are `InvalidJWSError` (`JWS_INVALID`), `ResponseProofError` (`RESPONSE_PROOF_INVALID`), `NeedsAuthorizationError` (`NEEDS_AUTHORIZATION_INVALID`), `ConsentFlowError` (`CONSENT_FLOW_FAILED`) and `kyaos.connections.ConnectionFlowError` (`CONNECTION_FLOW_FAILED`). The catalog still holds the old `VP_*` codes and classes; nothing raises them.

### `SessionManager`

```typescript
const session = new SessionManager({ secret: process.env.JWT_SECRET!, ttl: 600 })

const token = await session.issue({ agentDid, scopes })
const claims = await session.verify(token)
```

Signs and verifies JWTs with HMAC (HS256) using a symmetric secret. The constructor requires a secret of at least 16 characters and a positive integer `ttl` in seconds, and throws otherwise.

Use this only when you control all verifiers and can securely store and rotate the secret. A session outlives revocation checks for as long as its `ttl`, so keep it short.

## Audit

The package exports the audit building blocks the gate uses: `AuditTrail`, `MemoryAuditSink`, `TeeAuditSink`, `HttpAuditRecorderClient` (with `check(producer)`, `POST /v1/audit/check`), `createAuditDelivery`, `MemoryAuditOutbox`, `DurableOutbox`, `validateAuditEvent`. Delivery modes are `required`, `buffered` and `best-effort` (the default: a failed write is a warning). A service normally gets all of this from [the gate](./mcp.md) without writing any of it.

The audit zod schemas are exported too: `auditProducerEventSchema`, `signerRefSchema`, `evidenceRefSchema`, `partyRefSchema`, `auditEventDetailsSchema` and `authorizationEvidenceSchema`. Since 4.0.0 they are zod 4 schemas.

## What `AgentWallet` is still for

`AgentWallet` is an encrypted local store for a key, a DID and credentials. It is **not** how agents hold identity: an agent signs through a `Signer`. It remains for key material an issuer owns, such as the issuer wallet written by [`helix did create`](./cli.md) and read by the CLI and the [MCP operator server](./mcp-server.md).

```typescript
import { AgentWallet } from '@helixid/sdk-js'

const wallet = await AgentWallet.load('./issuer.enc', process.env.HELIX_WALLET_PASSPHRASE!)
wallet.getDID()
```

The private key is encrypted at rest with AES-256-GCM under a key derived from the passphrase (PBKDF2, SHA-256).

Storage is pluggable. `FileWalletStorage` is the default; `PostgresWalletStorage(db, tableName = 'agent_wallets')` stores the encrypted payload in a table instead, and anything implementing `WalletStorage` (`exists`, `save`, `load`) works. The store only ever sees the already-encrypted payload.

## Local signing primitives

For issuers that sign with their own keys.

| Export | Purpose |
| --- | --- |
| `generateKeyPair()`, `signData()`, `verifySignature()`, `publicKeyToMultibase()`, `multibaseToPublicKeyHex()` | Ed25519 key and signature helpers. |
| `generateAgentKey()`, `agentPublicKey()`, `toPublicKeyJwk()`, `toDidKey()`, `publicKeyFromDidKey()` | An agent's own key, generated on this host. |
| `createEd25519Proof()`, `verifyEd25519Proof()` | Create and check a linked-data proof on a credential. |
| `signAttestationDocument()`, `CredentialStore` | Sign a document with an `eddsa-jcs-2022` Data Integrity proof; hold an agent's base visas and service visas (`presentChain()`). |
| `hashCanonicalPayload()`, `toCanonicalJson()`, `base58btcEncode()`, `base58btcDecode()`, `kyaos.canonicalize()` | Canonical JSON (RFC 8785) and hashing. |
| `buildDIDDocument()` | Build a DID document for a DID and public key. |
| `buildEntityCard()`, `resolveEntityCard()`, `fetchEntityCard()`, `validateEntityCard()` | Build, fetch and check an Entity Card. |
| `buildStatusListCredential()`, `createStatusList()`, `getBit()` | Build a BitstringStatusList and read a bit from one. |

## Upgrading to 4.0.0

`@helixid/sdk-js` 4.0.0 is made for a Helix that serves the new connection answers (`outcome`, `returnUrl`, fix links), as the hosted service does. It also signs `userRef` and reads a missing `outcome` as `link_created`, so connections still work with an older Helix server.

| What changed | What to do |
| --- | --- |
| `userRef` (connections) and `forUser` (consent, and `user` on `helixTransport`) are now `appUserId`. | Rename them. The old names stay as deprecated aliases, so nothing breaks yet. Giving an old and the new name with different values is refused: `invalid_request` for connections, `app_user_id_conflict` for consent. |
| `connections.connect` returns a union by `outcome`: `link_created`, `link_reused` or `already_connected`. | Check `outcome` before reading `authorizationUrl`: `already_connected` has none. Pass the whole result to `waitUntilActive`. |
| The `github` entry is gone from `CONNECTOR_RESOURCES`. GitHub is `github-app`. | Use `connector: 'github-app'`. A `{ connector: 'github' }` token target with no `resource` now throws `connection_resource_required`. |
| `connections.getToken(target, { scope })`: `scope` is required, and the options are no longer optional. | Name the scope the action needs, e.g. `{ scope: [repoScope('read', 'acme/api')] }`. Without it, `getToken` throws `ConnectionFlowError` with reason `scope_required` and sends nothing; Helix also refuses a token request with no scope (`400 invalid_scope`). |
| `getToken` throws `connection_refused` (HTTP 502) when Helix answers with no access token. | Nothing: it used to return an `accessToken` of `undefined`. |
| `kyaos.connections.tools` returns a third tool, `request_connection`, after `list_connections` and `disconnect_connection`. | Pass it to the model too, or pick the tools you want by `name`. |
| `ConnectInput`, `TokenTarget` and `ConnectionToolsOptions` are type aliases now. | Nothing, unless you extended them as interfaces. |
| zod 4 (4.6.6 or newer) replaces zod 3. The exported audit schemas are zod 4 schemas, with zod 4's types and error shape; `validateAuditEvent` issue messages are zod 4's. | Use zod 4 wherever you compose or parse with those schemas. |
| Documents from outside over 1 MiB are refused before validation. | Nothing, unless you handle larger documents: raise it with `setMaxDocumentBytes` or `maxDocumentBytes`. See [Document size limit](#document-size-limit). |

New in 4.0.0: `returnUrl` on `connect`, `fixUrl` on `ConnectionFlowError` and `ConsentFlowError`, and `kyaos.connections.gitEnv(token)`. `@helixid/cli` 0.7.0 adds [`helix connect`](./cli.md#connections).

## Removed since earlier releases

If you are upgrading, these no longer exist:

| Removed | Use instead |
| --- | --- |
| `client.signVP()`, `VPBuilder`, `verifyVP()` | There are no Verifiable Presentations. The agent signs each request with `kyaos.withRequestProof()` (or `helixTransport`); the service verifies with the gate in `@helixid/mcp-middleware`. |
| `HELIX_VP_HEADER`, `helixVPHeaders()`, `readHelixVPHeader()`, `readHelixVPMeta()`, `encodeHelixVP()`, `decodeHelixVP()` | There is no `X-Helix-VP` header. The proof rides in the MCP request's `_meta`. |
| `client.delegateAuthority()` | `kyaos.handOff()`: the agent signs the link itself. |
| `client.issueServiceDelegationGrant()`, `client.getAgentScopes()` | User consent: `kyaos.consent.callWithConsent()` (or `helixTransport`). `POST /v1/grants` is gone too. |
| `checkScope()`, `requireScope()` | The gate's `toolScopes`. |
| `renewConsentHop()`, `ConsentHopKeeper`, `renewBefore` | Nothing. A service visa is never renewed; when it ends the user is asked again. |
| `CredentialStore.identity`, `setIdentity()` | Nothing. Agents have no identity credential; `CredentialStore` holds `{ agentDid, attestations, hops }`. |
| `client.recordAuditEvent()`, `client.auditSink()` | The gate sends audit by itself; `HttpAuditRecorderClient` for your own trail. |
| `HelixClient.enroll`, `requestOnboardingChallenge`, `completeOnboarding` | Create the agent in the console or through the API; `helix init` for an agent that holds its own key. |
| `AgentWallet.create`, `AgentWallet.generateKeypair`, `AgentWallet.fromKeypairAndCredential` | Agents sign through a `Signer`. Issuer wallets are created with `helix did create`. |
| `HELIX_AGENT_KID` | Nothing. `EnvSigner.fromEnv()` finds the key id in the DID document. |
