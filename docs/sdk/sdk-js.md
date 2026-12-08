---
id: sdk-js
title: "@helixid/sdk-js"
sidebar_label: "@helixid/sdk-js"
sidebar_position: 1
description: The main HelixID SDK — the signers, the per-request proof, own-key onboarding, HelixClient and sessions.
---

# `@helixid/sdk-js`

The main SDK. Install it in the agent, to sign each request, and in operator tooling. A service installs [`@helixid/mcp-middleware`](./mcp.md), which builds on this package.

```bash
npm install @helixid/sdk-js
```

This page describes `@helixid/sdk-js` 1.0.1.

:::note[The package is `@helixid/sdk-js`]
Not `@helixid/sdk`. Earlier planning documents used the shorter name; the published package is `@helixid/sdk-js`.
:::

## The model: the agent signs each request

An agent holds one `AgentIdentityCredential` and one `CapabilityAttestationCredential` per scope. They are published on its Entity Card (`card.json`), which is reachable from its DID document. The agent does not send them.

For each call, the agent signs a **request proof** with its key and puts it in the MCP request's `_meta`. The service verifies the proof in its own process and reads the agent's card itself.

| Step | Export |
| --- | --- |
| Build a signer for a Helix-held key | `HelixCustodialSigner` |
| Build a signer for the agent's own key | `EnvSigner` (also `kyaos.EnvSigner`) |
| Sign a request | `kyaos.withRequestProof(call, signer, { audience, chain? })` |
| Enroll an agent that holds its own key | `helixInit()`, `activateAgent()` — what `helix init` and `helix activate` run |
| Handle a `needs_authorization` answer | `kyaos.handleNeedsAuthorization()`, `kyaos.retryWithResume()` |

## Signers

A signer is whatever holds the agent's key, or reaches it. Everything that signs takes a `Signer`, so application code is the same for both kinds. Only the line that builds the signer differs.

### `HelixCustodialSigner` — Helix-held key (default)

HelixID keeps the key. The signer holds no key: each `sign()` calls `POST /v1/agents/{did}/sign`.

```typescript
import { HelixCustodialSigner } from '@helixid/sdk-js'

const signer = new HelixCustodialSigner({
  apiUrl: 'https://api.helixid.dev',
  did: process.env.AGENT_DID!,
  apiKey: process.env.HELIX_API_KEY!, // this agent's API key
})
```

| Option | Purpose |
| --- | --- |
| `apiUrl` | The HelixID API. |
| `did` | The agent's DID. |
| `apiKey` | An API key. A key is tied to one agent: it can only sign for that agent. |
| `adminApiKey` | Self-hosted server: the admin key, in place of `apiKey`. |
| `kid` | The key's fragment in the DID document. Default `key-1`. |
| `subject` | What the DID is: `agent` (default), `service` or `owner`. |

### `EnvSigner` — own key

The agent holds its key. The signer reads it from an environment variable at each signature and never keeps it.

```typescript
import { kyaos } from '@helixid/sdk-js'

const signer = new kyaos.EnvSigner({ did: process.env.AGENT_DID! }) // key in HELIX_SIGNING_KEY
```

| Option | Purpose |
| --- | --- |
| `did` | The agent's DID. |
| `kid` | The key's fragment in the DID document. Default `key-1`. |
| `envVar` | The variable holding the private key. Default `HELIX_SIGNING_KEY`. |

`helix init` writes the key to `signing-key.env` in the output directory. See [`@helixid/cli`](./cli.md#onboarding-an-agent-that-holds-its-own-key).

## The request proof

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

`withRequestProof` takes a tool call (`{ name, arguments }`) or a JSON-RPC request (`{ method, params }`) and returns `{ method, params }` with the proof in `params._meta`. The call is a normal MCP JSON-RPC `tools/call`, POSTed to the service's `/mcp`.

| Option | Purpose |
| --- | --- |
| `audience` | The service's DID. Required. The proof is valid at that service only. |
| `chain` | The grant the agent acts under: the delegation chain, root to leaf. Leave it out when the agent acts on its own attestations. |

A proof is bound to one request body and one service. It carries a nonce and lives 60 seconds at most. Sign a fresh one for every call; the verifier refuses a proof it has already seen.

`kyaos.mintRequestProof(call, signer, { audience })` returns the proof alone, and `kyaos.attachChain(hops)` the `_meta` member that carries a chain, for callers that build `_meta` themselves.

## When the service answers `needs_authorization`

An agent with a DID but no grant for a tool gets `needs_authorization` instead of a result, with a consent link and a resume token. The user opens the link and approves. The agent then retries with the resume token.

`kyaos.handleNeedsAuthorization()` checks the answer before the link is shown to anyone, and `kyaos.retryWithResume()` sends the retry.

## Own-key onboarding

`helixInit(options)` generates the agent's key on this host and registers only its public half. `activateAgent(options)` asks HelixID to check the documents you published on your own domain and activate the agent. They are what [`helix init` and `helix activate`](./cli.md#onboarding-an-agent-that-holds-its-own-key) run, for hosts that would rather call a function than a CLI.

## Verifying

A service does not call this package directly. It uses the gate in [`@helixid/mcp-middleware`](./mcp.md), which runs the verifier in the service's own process.

The verifier itself is `kyaos.verifier.verify(input, seams, options)`. It resolves the agent's DID document and card, and checks the proof, the attestations, the grant and revocation status. `POST /v1/verify` on the API runs the same verifier for callers that want HelixID to do it.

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
| `new HelixClient({ apiKey })` | An API key for the hosted HelixID API, sent as `Authorization: Bearer <apiKey>`. No URL is needed; the client uses `https://api.helixid.dev`. |
| `new HelixClient(apiUrl, { apiKey })` | The same, against a URL you name. An explicit URL always wins. |
| `new HelixClient()` | No API configured. Every API-backed method throws (`SDKOnlyModeNoAPIError` for most). Only the local primitives are usable. |

:::caution[`{ adminApiKey }` alone does not select a server]
Only `apiKey` supplies a default URL. `new HelixClient({ adminApiKey })` with no URL has no API configured and its calls throw. Environment variables are not read by the constructor: pass the URL yourself.
:::

An API key is tied to one agent or one service. An agent's key can only sign for that agent; a service's key can only write audit for that service.

### Methods

| Method | Purpose |
| --- | --- |
| `createDID({ subjectType, domains? })` | Generate a keypair locally and register the public key with `POST /v1/dids`. Returns `{ did, keyPair, didDocument, hederaTransactionId }`. Not used for agents. |
| `resolveDID(did, { live? })` | Resolve a DID through the API. |
| `addServiceEndpoint(did, endpoint)` / `removeServiceEndpoint(did, endpointId)` | Add or remove a DID service endpoint. |
| `deactivateDID(did, reason)` | Deactivate a DID. |
| `createService(input)` | Create a service (`POST /v1/services`). |
| `issueVC(options)` | Have the server's issuer sign a credential (`POST /v1/vcs`). |
| `getVC(vcId)` | Fetch a credential. |
| `listVCs({ subjectDid?, status?, limit? })` | List credential summaries. |
| `revokeVC(vcId)` | Revoke a credential. |
| `renewVC(vcId, { privilegeScopes?, expiresInSeconds? })` | Renew a credential with optional overrides. |
| `registerVC(vc)` | Register a credential that was signed outside the server, so the server holds it and can list and revoke it. |
| `checkVCStatus(vc)` | Return `active`, `revoked` or `expired`. |
| `getStatusList(listId)` | Fetch a status list credential. |
| `createStatusList({ listId?, length? })` | Create a status list credential. |
| `getAuditLog(filters?)` | Read the audit log, one page at a time. |
| `onboardAgent(enrollmentToken, domains = [])` | Redeem an enrollment token from `POST /v1/enrollment-tokens`. Returns `{ agentDid, vcId }`. Agents are normally created in the console or with `helix init` instead. |
| `requestUserChallenge(userDid)` / `verifyUserChallenge(challengeId, signature)` | Request and answer a user-verification challenge. |
| `fetchSessionPublicKey()` / `verifySessionToken(token, publicKeyHex)` | Fetch the API's session public key, and verify a session token against it. |

On a self-hosted server, everything that writes or lists needs the admin key.

Grants have no client method yet. Call the routes directly: `POST /v1/grants`, `POST /v1/grants/:id/hops`, `DELETE /v1/grants/:id`. See [Delegation & Grants](../concepts/delegation.md).

## Sessions, resolver, errors

| Export | Purpose |
| --- | --- |
| `new SessionManager({ secret, ttl })` | Issue and verify your own HMAC session tokens. See below. |
| `verifyJWT(token, publicKeyHex)` | Verify an EdDSA session token locally, given the public key. |
| `new HelixDidResolver({ baseUrl }).resolve(did, { live? })` | Resolve a DID via the HelixID API into a DID Resolution result. |
| `mapApiError(body)` | Convert an API error body into a typed `HelixError`. `HelixClient` does this for you. |

The package re-exports the `HelixError` classes and the `ErrorCode` catalog, so `error.code` can be matched against the same codes the API returns.

### `SessionManager`

```typescript
const session = new SessionManager({ secret: process.env.JWT_SECRET!, ttl: 600 })

const token = await session.issue({ agentDid, scopes })
const claims = await session.verify(token)
```

Signs and verifies JWTs with HMAC (HS256) using a symmetric secret. The constructor requires a secret of at least 16 characters and a positive integer `ttl` in seconds, and throws otherwise.

Use this only when you control all verifiers and can securely store and rotate the secret. A session outlives revocation checks for as long as its `ttl`, so keep it short.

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
| `createEd25519Proof()`, `verifyEd25519Proof()` | Create and check a linked-data proof on a credential. |
| `hashCanonicalPayload()`, `toCanonicalJson()`, `base58btcEncode()`, `base58btcDecode()` | Canonical JSON and hashing. |
| `buildDIDDocument()` | Build a DID document for a DID and public key. |
| `buildStatusListCredential()`, `createStatusList()`, `getBit()` | Build a BitstringStatusList and read a bit from one. |

## Removed since earlier releases

If you are upgrading, these no longer exist:

| Removed | Use instead |
| --- | --- |
| `client.signVP()`, `VPBuilder`, `verifyVP()` | There are no Verifiable Presentations. The agent signs each request with `kyaos.withRequestProof()`; the service verifies with the gate in `@helixid/mcp-middleware`. |
| `HELIX_VP_HEADER`, `helixVPHeaders()`, `readHelixVPHeader()`, `readHelixVPMeta()`, `encodeHelixVP()`, `decodeHelixVP()` | There is no `X-Helix-VP` header. The proof rides in the MCP request's `_meta`. |
| `client.delegateAuthority()` | `POST /v1/grants/:id/hops`. |
| `client.issueServiceDelegationGrant()`, `client.getAgentScopes()` | `POST /v1/grants`, or the consent link a `needs_authorization` answer carries. |
| `checkScope()`, `requireScope()` | The gate's `toolScopes`. |
| `HelixClient.enroll`, `requestOnboardingChallenge`, `completeOnboarding` | Create the agent in the console or through the API; `helix init` for an agent that holds its own key. |
| `AgentWallet.create`, `AgentWallet.generateKeypair`, `AgentWallet.fromKeypairAndCredential` | Agents sign through a `Signer`. Issuer wallets are created with `helix did create`. |
