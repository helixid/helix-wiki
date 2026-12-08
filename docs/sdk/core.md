---
id: core
title: The core API layer
sidebar_label: "@helixid/core"
sidebar_position: 2
description: The server-side package that holds HelixID's API implementation — and why you don't install it in an application.
---

# The core API layer

`@helixid/core` is the package that holds HelixID's **API implementation**: Fastify route plugins, services, repositories, storage drivers, caching, key custody, consent, revocation, the agent registry and audit. It lives in [`helix-core`](https://github.com/helixid/helix-core) and is published on npm under Apache 2.0. The current version is **6.0.1**.

```bash
npm install @helixid/core
```

Two servers are built on it: the open-source [`helixid`](https://github.com/helixid/helixid) server you run yourself, and the hosted HelixID service at `api.helixid.dev`. Both take it as an npm dependency; neither copies its code.

:::danger[Do not install this in an application]
This is a **server-side dependency**. You install it to build or run a HelixID API server. You do not add it to an agent, a verifier, or an integration.

If you are building against HelixID, you want [`@helixid/sdk-js`](./sdk-js.md) or the [Python SDK](./sdk-py.md). Everything an agent or verifier needs is there, and it talks to a server built on this package over HTTP.
:::

:::note[Version history]
`@helixid/core` at **0.1.x** was an older, different package from before the repository split. From 1.0.0 the name is the API layer described here.

- **4.0.0** removed Verifiable Presentations: agents prove each call with a request proof, and `POST /v1/verify` runs the verifier. The service delegation-grant routes went with them.
- **5.0.0** removed the agent's identity credential. An agent is its passport (its DID), its base visas (capability attestations, `CapabilityAttestationCredential`) and the service visas (grants, `DelegationCredential`) given to it. The agent's account signs its base visas, and each carries the agent's `maxDelegationDepth`. A Helix-held key became the built-in custody default, and `POST /v1/agents/:did/revoke` was added. A consent became one service visa for the duration the user chose, never renewed; `POST /v1/grants` and consent renewal were removed.
- **6.0.0** made the consent page open only with a consent pass the service signs, added `POST /v1/consent/challenges` and `reuseLiveGrant`, and named the HelixID API in every service's DID document (`#helix`).

The open-source `helixid` server depends on `^6.0.0`. These docs describe 6.0.1.
:::

## What lives here

| Area | Responsibility |
| --- | --- |
| `routes/` | The HTTP surface as Fastify plugins: every endpoint in the [API reference](./http-api.md) |
| `services/` | Business logic: DIDs, credentials and service visas, agents, services, key custody, consent, revocation, status lists, Entity Cards, the agent registry |
| `services/custody/` | The custody choice, and the key store that keeps Helix-held keys encrypted (AES-256-GCM) |
| `services/consent/` | Consent requests, the consent page, and the user's own `did:key` that signs each service visa |
| `repositories/` | Persistence, behind an interface |
| `storage/` | Storage drivers: SQLite and Postgres |
| `cache/` | DID document and status-list caching: in-process, with an optional Redis second layer |
| `audit/` | The audit recorder and the [audit log contract](../security/security-model.md#audit-log-contract) |
| `cli/` | `helix-audit`: lists, exports and verifies audit ledgers, from the database, an export file, or a running API |
| `middleware/` | Error handling and request logging |
| `hedera/` | Optional `did:hedera` support |
| `core/` | Config schema, crypto, credential and card schemas, the DID resolver |

## How a server uses it

A server is a composition root: load config, pick storage and cache, construct the services, register the route plugins, listen. The package exports everything needed for that: `loadConfigFromEnv`, the repositories and services, `DbKeyStore`, `createDidCache` / `createStatusListCache`, `createHederaClient`, `errorHandler`, and the route plugins (`didRoutes`, `didWebRoutes`, `vcRoutes`, `statusListRoutes`, `revocationRoutes`, `eventRoutes`, `verifyRoutes`, `sessionRoutes`, `agentRoutes`, `credentialRoutes`, `serviceProviderRoutes`, `custodyRoutes`, `consentRoutes`, `entityCardRoutes`, `registryRoutes`, `auditLogRoutes`, `auditRoutes`). `src/server.ts` in the repository is core's own reference server; `src/server.ts` in `helixid` is the open-source one.

Who may call a route is the one thing that differs between deployments, so the agent, custody, credential, DID and service routes take an `authorize(request, action)` function. Without one they compare `x-admin-api-key` with the configured admin key. The open-source server keeps the admin key; the hosted service passes its own account checks. See [HTTP API](./http-api.md#authentication).

The two servers differ in one more way. Core's built-in custody default is a Helix-held key with the DID document served by Helix. The open-source server holds no agent keys: it passes an own-key default and a key store that refuses to generate or sign, so `keyCustody: "helix"` is refused there.

Configuration is covered in [Environment & Configuration](../self-hosting/configuration.md).

## Why it is a separate package

Keeping the API implementation in its own package means the layer that makes trust decisions has **one home** rather than copies that drift apart. The server repositories stay thin, runnable shells that compose this package, and the logic itself is versioned and tested in one place.

See [Project Structure](../get-started/project-structure.md#how-helixid-and-helix-core-fit-together) for how the two fit together.

## Where signing and verification happen

- **Signing.** An agent that holds its own key signs in its own process, and the server never sees the key. On the hosted service, an agent whose key Helix holds asks the server to sign: `POST /v1/agents/{did}/sign`. The open-source server refuses that route.
- **Verification.** A service verifies each call in its own process, with the gate in [`@helixid/mcp-middleware`](./mcp.md). The server is not asked per call. `POST /v1/verify` runs the same verifier for callers that do not run the SDK.

The SDKs carry the signers, the request proof and the verifier. See [`@helixid/sdk-js`](./sdk-js.md).

:::warning[Never re-implement what the core owns]
Adapters, middleware, and examples must not hand-roll canonicalization, base58/base64url encoding, Ed25519 signing, or verification semantics. Divergent crypto behaviour between two paths that are supposed to agree is a security bug, not a style problem. This is enforced in review. See [Coding Standards](../contributing/coding-standards.md).
:::

## Cache TTLs

The **API-side caches** for DID records and status lists are configurable, with an optional Redis second layer. Their TTLs come from `DID_CACHE_L1_TTL_SECONDS`, `DID_CACHE_L2_TTL_SECONDS`, `STATUS_LIST_CACHE_L1_TTL_SECONDS`, and `STATUS_LIST_CACHE_L2_TTL_SECONDS`. See [Environment & Configuration](../self-hosting/configuration.md#cache).

See [Performance & Caching](../architecture/performance-and-caching.md).

## Hedera

`did:hedera` support is loaded dynamically. [`@helixid/did-hedera`](./did-hedera.md) is not a dependency of this package, not even an optional one: install it yourself when you set `DID_METHOD=hedera` or need to resolve `did:hedera` identifiers. Without it, `did:key` and `did:web` work with no ledger dependency at all, and any attempt to create or resolve a `did:hedera` fails with an error naming the missing package. The core never requires a DLT.
