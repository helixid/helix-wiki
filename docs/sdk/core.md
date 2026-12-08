---
id: core
title: The core API layer
sidebar_label: "@helixid/core"
sidebar_position: 2
description: The server-side package that holds HelixID's API implementation — and why you don't install it in an application.
---

# The core API layer

`@helixid/core` is the package that holds HelixID's **API implementation** — Fastify route plugins, services, repositories, storage drivers, caching, key custody and audit. It lives in [`helix-core`](https://github.com/helixid/helix-core) and is published on npm. The current version is **4.1.0**.

```bash
npm install @helixid/core
```

:::danger[Do not install this in an application]
This is a **server-side dependency**. You install it to build or run a HelixID API server. You do not add it to an agent, a verifier, or an integration.

If you are building against HelixID, you want [`@helixid/sdk-js`](./sdk-js.md) or the [Python SDK](./sdk-py.md). Everything an agent or verifier needs is there, and it talks to a server built on this package over HTTP.
:::

:::note[Version history]
`@helixid/core` at **0.1.x** was an older, different package from before the repository split; anything still depending on `^0.1.5` is using that line. From 1.0.0 the name is the API layer described here. 4.0.0 removed Verifiable Presentations: agents prove each call with a request proof, and `POST /v1/verify` runs the verifier. It also added the choice of key custody (a Helix-held key or the agent's own), the identity credential and per-scope attestations, Entity Cards, grants as chains of hops, and the agent registry.

The open-source [`helixid`](https://github.com/helixid/helixid) server depends on `^4.1.0`. These docs describe 4.1.0.
:::

## What lives here

| Area | Responsibility |
| --- | --- |
| `routes/` | The HTTP surface as Fastify plugins — every endpoint in the [API reference](./http-api.md) |
| `services/` | Business logic — DIDs, credentials, agents, services, key custody, grants, consent, revocation |
| `services/custody/` | The custody choice, and the key store that keeps Helix-held keys encrypted (AES-256-GCM) |
| `repositories/` | Persistence, behind an interface |
| `storage/` | Storage drivers — SQLite and Postgres |
| `cache/` | DID document and status-list caching: in-process, with an optional Redis second layer |
| `audit/` | The [audit log contract](../security/security-model.md#audit-log-contract) |
| `middleware/` | Error handling and request logging |
| `hedera/` | Optional `did:hedera` support |
| `core/` | Config schema, crypto, credential schemas, the DID resolver |

## How a server uses it

A server is a composition root: load config, pick storage and cache, construct the services, register the route plugins, listen. The package exports everything needed for that — `loadConfigFromEnv`, the repositories and services, `AesGcmKeyCustody`, `createDidCache` / `createStatusListCache`, `createHederaClient`, `errorHandler`, and the route plugins (among them `didRoutes`, `didWebRoutes`, `vcRoutes`, `statusListRoutes`, `verifyRoutes`, `agentRoutes`, `serviceProviderRoutes`, `custodyRoutes`, `consentRoutes`, `entityCardRoutes`, `auditLogRoutes`). `src/server.ts` in the repository is a complete working example.

Who may call a route is the one thing that differs between deployments, so the DID and service routes take an `authorize(request, action)` function. Without one they fall back to comparing `x-admin-api-key` with the configured admin key. See [HTTP API](./http-api.md#authentication).

Configuration is covered in [Environment & Configuration](../self-hosting/configuration.md).

## Why it is a separate package

Keeping the API implementation in its own package means the layer that makes trust decisions has **one home** rather than copies that drift apart. The server repository stays thin — a runnable shell that composes this package — and the logic itself is versioned and tested in one place.

See [Project Structure](../get-started/project-structure.md#how-helixid-and-helix-core-fit-together) for how the two fit together.

## Where signing and verification happen

- **Signing.** For an agent with a Helix-held key, the default, the server signs when the agent asks: `POST /v1/agents/{did}/sign`. An agent that holds its own key signs in its own process, and the server never sees the key.
- **Verification.** A service verifies each call in its own process, with the gate in [`@helixid/mcp-middleware`](./mcp.md). The server is not asked per call. `POST /v1/verify` runs the same verifier for callers that want HelixID to do it.

The SDKs carry the signers, the request proof and the verifier. See [`@helixid/sdk-js`](./sdk-js.md).

:::warning[Never re-implement what the core owns]
Adapters, middleware, and examples must not hand-roll canonicalization, base58/base64url encoding, Ed25519 signing, or verification semantics. Divergent crypto behaviour between two paths that are supposed to agree is a security bug, not a style problem. This is enforced in review — see [Coding Standards](../contributing/coding-standards.md).
:::

## Cache TTLs

The **API-side caches** for DID records and the hosted status list are configurable, with an optional Redis second layer. Their TTLs come from `DID_CACHE_L1_TTL_SECONDS`, `DID_CACHE_L2_TTL_SECONDS`, `STATUS_LIST_CACHE_L1_TTL_SECONDS`, and `STATUS_LIST_CACHE_L2_TTL_SECONDS`.

See [Performance & Caching](../architecture/performance-and-caching.md).

## Hedera

`did:hedera` support is loaded dynamically. [`@helixid/did-hedera`](./did-hedera.md) is not a dependency of this package, not even an optional one: install it yourself when you set `DID_METHOD=hedera` or need to resolve `did:hedera` identifiers. Without it, `did:key` and `did:web` work with no ledger dependency at all, and any attempt to create or resolve a `did:hedera` fails with an error naming the missing package. The core never requires a DLT.
