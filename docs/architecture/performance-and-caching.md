---
id: performance-and-caching
title: Performance & Caching
sidebar_label: Performance & Caching
sidebar_position: 3
description: Where the latency actually is, what is cached and for how long, and why the DLT write path never touches verification.
---

# Performance & Caching

> "DLT is slow" is the first objection. Here is where the time actually goes.

Any ledger latency exists only on the **write path** — anchoring a DID. The **verification path**, which is what matters for real-time agent interactions, never writes to a ledger, and with `did:web` never reads one either.

## What a verification costs

A service verifies each call in its own process, inside the gate. There is no call to the HelixID API per request. The cost of one verification is signature checks, plus whatever public documents the verifier has to read.

| Step | Where it runs | Network hop? |
| --- | --- | --- |
| Check the request proof: signature, audience, request body, window | Inside the service | No. CPU only. |
| Check the nonce against the replay store | Inside the service | Only if the store is shared (Redis or DynamoDB). The default is in memory. |
| Resolve the agent's DID document | Inside the service | One HTTPS GET for `did:web`, on every resolution: the default resolver keeps no copy. `did:key` resolves from the DID itself. |
| Read the agent's Entity Card | Inside the service | One HTTPS GET, not cached by default. |
| Check the base visas (capability attestations), and each service visa (grant, `DelegationCredential`) in the chain | Inside the service | No, beyond resolving each signer's DID document. |
| Check revocation | Inside the service | One HTTPS GET per status list read, unless the status cache holds it. |

Every fetch goes through the verifier's resolution fetch: HTTPS only, public addresses only, redirects only to the same origin, a 5-second timeout and a 1 MiB size limit.

This page does not publish millisecond figures. The numbers depend on where the service sits relative to the documents it reads, and on how long the chain of service visas is. Measure in your own deployment.

An agent with a Helix-held key adds one call of its own before the request: it asks HelixID to sign the proof. An agent that holds its own key signs locally.

### What is never on the path

Nothing in verification asks the *issuer* to vouch for this specific request. The credentials were signed in advance; the service checks those signatures and reads a status list. Compare a token-introspection design, where every check is a call to the party that issued the token, and that call cannot be cached because being asked fresh is its entire purpose. A status list is one shared document per issuer, served with an ETag, so a verifier can revalidate it cheaply. See [what verification does and does not depend on](../concepts/offline-verification.md).

**Context:** an LLM inference call typically takes from hundreds of milliseconds to several seconds. A few static-document reads are small against that budget.

## Where HelixID helps on latency, and where it does not

Not on a single internal call. A cached OAuth token is checked in process with no reads at all. For internal APIs inside one trust domain, OAuth is the simpler and faster choice.

The case for HelixID is **delegation chains and cross-organization calls**. The request carries its whole chain, so the service checks every service visa itself, without asking any delegating agent or issuer to approve the request. What grows with the chain is signature checks and DID lookups, not calls to an OAuth server. See [Comparisons](../comparisons/why-not-just-use.md).

## Caching architecture

### 1. The service's verifier

The verifier inside the gate keeps a status cache (`statusCache`) for the status lists it reads and the verdicts it reached, and a replay store for nonces (`nonceStore`). Both default to memory in the one process. With several instances of a service, share them: pass a `RedisStatusCacheStore` as the status cache's `store`, and use a Redis or DynamoDB nonce store.

The status cache takes these options (`statusCache: { ... }` on the local verifier):

| Option | Default | What it bounds |
| --- | --- | --- |
| `statusCacheTtl` | 300 s | How long any status list or verdict is kept. |
| `highPrivilegeScopes` / `highPrivilegeTtl` | none / 60 s | A read for a request that touches one of these scopes is kept at most `highPrivilegeTtl`, which cannot exceed 60 s. |
| `maxStaleSeconds` | 60 s | How long a list may be served past its own `validUntil`. |

A cached read is not fresh, and that lowers the request's level from `L3` to `L2`. A tool whose minimum level is `L3` (the gate's default) therefore reads the status list live every time, past the cache. Forwarded calls keep their chain verdicts in a verification cache with the same limits.

A revocation signal from Helix (`GET /v1/events/revocations`, or a webhook push) deletes the cached verdict and its list at once, so the next read is live. The signal is optional and only a hint: authority still comes from the chain and the list.

A cached status list is a revocation-latency dial: for tools that accept `L2`, a revoked agent keeps working until the cached copy expires or a signal arrives.

### 2. The API's DID and status-list caches

The API keeps two caches of its own. Both are two-layer caches:

| Layer | What it is | When it is used |
| --- | --- | --- |
| **L1** | A map in the API process's memory. | Always, unless `CACHE_ENABLED=false`. |
| **L2** | Redis, shared between API instances. | Only when `HELIX_CACHE_ADAPTER=redis`, `CACHE_L2_ENABLED=true`, and `REDIS_URL` is set. |

A read checks L1, then L2; an L2 hit is copied back into L1. A write goes to both. An invalidation deletes from both.

- **The DID cache** serves `GET /v1/dids/:did`. Every cached read still checks the database for a deactivation, so a deactivated DID is never served from the cache. A changed DID document (an added or removed service endpoint) is updated on the instance that made the change; **other API instances keep their own L1 copy until its TTL runs out.** `?live=true` skips the cache.
- **The status-list cache** holds the signed list that an issuer with its own key submitted (`PUT /v1/status-list/:listId`), so other instances can serve it. It never decides a revocation: each `GET /v1/status-list/:listId` compares the list against the stored bits, and a list that does not match them is not served (503 `STATUS_LIST_UNSIGNED` while the issuer has not signed the current bits). With more than one API instance, share this cache through Redis.

| Variable | Default | Bounds | What it bounds |
| --- | --- | --- | --- |
| `DID_CACHE_L1_TTL_SECONDS` | `300` | 1–3600 | In-process staleness of a changed DID record. |
| `DID_CACHE_L2_TTL_SECONDS` | `900` | 1–86400 | Redis staleness of a changed DID record. |
| `STATUS_LIST_CACHE_L1_TTL_SECONDS` | `60` | 1–3600 | How long an instance keeps an issuer-signed list in memory. |
| `STATUS_LIST_CACHE_L2_TTL_SECONDS` | `300` | 1–86400 | How long Redis keeps it. |

An entry never outlives the list's own validity window. Lists the API signs itself are valid for `STATUS_LIST_TTL_SECONDS` (default 3600) and re-signed `STATUS_LIST_REFRESH_BEFORE_SECONDS` (default 300) before they end.

### 3. HTTP caching by whoever fetches from the API

The API sets `Cache-Control` on what it serves, so verifiers, proxies, and CDNs know what they may hold:

| Document | `Cache-Control` |
| --- | --- |
| Status list, `GET /v1/status-list/:listId` | `no-cache`, with an `ETag` (a revalidation answers 304). A shared cache never hands out a copy from before a revocation. |
| Helix-hosted `did.json`, `card.json`, `jwks.json`, and `/.well-known/kya-os-card.json` | `public, max-age=300` |
| The Helix issuer's `/.well-known/did.json`, and `GET /v1/sessions/public-key` | `public, max-age=3600` |
| Consent requests, consent lookups, the consent page, and the agent registry | `no-store` |
| Revocation events stream | `no-cache, no-transform` |

A party that honours the `max-age` headers can see a changed DID document or card up to that long after the change, independently of the TTLs above. The gate's `serveIdentity` serves a service's own DID document and card with `public, max-age=300` too.

## Cache adapters

| Adapter | Status |
| --- | --- |
| `memory` — L1 in-process | Shipped, and the default |
| `redis` — L1 plus shared L2 | Shipped. Needs `REDIS_URL`. Redis also carries revocation signals between API instances. |

```bash
HELIX_CACHE_ADAPTER=redis
REDIS_URL=redis://localhost:6379
CACHE_ENABLED=true
CACHE_L2_ENABLED=true
DID_CACHE_L1_TTL_SECONDS=300
DID_CACHE_L2_TTL_SECONDS=900
STATUS_LIST_CACHE_L1_TTL_SECONDS=60
STATUS_LIST_CACHE_L2_TTL_SECONDS=300
```

See [Environment & Configuration](../self-hosting/configuration.md#cache).

## TTLs worth setting deliberately

| Setting | Default | What it bounds |
| --- | --- | --- |
| Status cache `statusCacheTtl` | 300 s | Revocation latency for tools that accept `L2` |
| Status cache `highPrivilegeTtl` | 60 s (and at most 60 s) | The same, for high-privilege scopes |
| `DID_CACHE_L1_TTL_SECONDS` | 300 | Staleness window for a changed DID record, per API instance |
| `DID_CACHE_L2_TTL_SECONDS` | 900 | The same, in Redis |
| `STATUS_LIST_TTL_SECONDS` | 3600 | Validity window of each status list the API signs |

:::caution[The status cache TTL is a revocation-latency dial]
Over-aggressive caching leads to use-after-revocation — a revoked agent keeps working until the cache expires. Choose the verifier's TTL from how quickly revocation must take effect, require `L3` for tools where that gap is not acceptable, and treat it as part of your threat model rather than as a throughput knob.
:::

One lifetime is fixed by design:

| Lifetime | Value |
| --- | --- |
| A request proof | 60 seconds at most. It is bound to one request body and one service, and its nonce is accepted once. |
