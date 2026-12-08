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
| Check the nonce against the replay store | Inside the service | Only if the store is shared (Redis, for example). The default is in memory. |
| Resolve the agent's DID document | Inside the service | One HTTPS GET for `did:web`. |
| Read the agent's Entity Card | Inside the service | One HTTPS GET. |
| Check the attestations, and each hop of a grant | Inside the service | No, beyond resolving each signer's DID document. |
| Check revocation | Inside the service | One HTTPS GET per status list read. |

This page does not publish millisecond figures. The numbers depend on where the service sits relative to the documents it reads, and on how long the grant's chain is. Measure in your own deployment.

An agent with a Helix-held key adds one call of its own before the request: it asks HelixID to sign the proof. An agent that holds its own key signs locally.

### What is never on the path

Nothing in verification asks the *issuer* to vouch for this specific request. The credentials were signed in advance; the service checks those signatures and reads a status list. Compare a token-introspection design, where every check is a call to the party that issued the token, and that call cannot be cached because being asked fresh is its entire purpose. A status list is one shared static document, so it can sit behind a CDN. See [what verification does and does not depend on](../concepts/offline-verification.md).

**Context:** an LLM inference call typically takes from hundreds of milliseconds to several seconds. A few static-document reads are small against that budget.

## Where HelixID helps on latency, and where it does not

Not on a single internal call. A cached OAuth token is checked in process with no reads at all. For internal APIs inside one trust domain, OAuth is the simpler and faster choice.

The case for HelixID is **delegation chains and cross-organization calls**. The request carries its whole chain, so the service checks every hop itself, without asking any delegating agent or issuer to approve the request. What grows with the chain is signature checks and DID lookups, not calls to an authorization server. See [Comparisons](../comparisons/why-not-just-use.md).

## Caching architecture

### 1. The service's verifier

The verifier inside the gate has a status cache for the status lists it reads (`statusCache`), and a replay store for nonces (`nonceStore`). Both default to memory in the one process. With several instances of a service, share them.

A cached status list is a revocation-latency dial: a revoked agent keeps working until the cached copy expires.

### 2. The API's DID and status-list caches

Used by the API when it serves DID records (`GET /v1/dids/:did`) and the status lists it hosts (`GET /v1/status-list/:listId`). These are two-layer caches:

| Layer | What it is | When it is used |
| --- | --- | --- |
| **L1** | A map in the API process's memory. | Always, unless `CACHE_ENABLED=false`. |
| **L2** | Redis, shared between API instances. | Only when `HELIX_CACHE_ADAPTER=redis`, `CACHE_L2_ENABLED=true`, and `REDIS_URL` is set. |

A read checks L1, then L2; an L2 hit is copied back into L1. A write goes to both. An invalidation deletes from both.

| Variable | Default | Bounds | What it bounds |
| --- | --- | --- | --- |
| `DID_CACHE_L1_TTL_SECONDS` | `300` | 1–3600 | In-process staleness of a DID record. |
| `DID_CACHE_L2_TTL_SECONDS` | `900` | 1–86400 | Redis staleness of a DID record. |
| `STATUS_LIST_CACHE_L1_TTL_SECONDS` | `60` | 1–3600 | In-process staleness of the hosted status list. |
| `STATUS_LIST_CACHE_L2_TTL_SECONDS` | `300` | 1–86400 | Redis staleness of the hosted status list. |

Revoking a credential deletes the status-list entry from both layers, and changing or deactivating a DID deletes its entry from both layers. That eviction reaches the instance that handled the request and the shared Redis layer. **Other API instances keep their own L1 copy until its TTL runs out.** With more than one instance, a revocation can therefore take up to `STATUS_LIST_CACHE_L1_TTL_SECONDS` to be seen everywhere, with or without Redis.

:::caution[This TTL is a revocation-latency dial]
Over-aggressive caching leads to use-after-revocation — a revoked agent keeps working until the cache expires. Choose the L1 TTL from how quickly revocation must take effect across all your instances, and treat it as part of your threat model rather than as a throughput knob.
:::

### 3. HTTP caching by whoever fetches from the API

The API sets `Cache-Control` on the public documents it serves, so verifiers, proxies, and CDNs may hold them. A party that honours those headers can see a revocation or a changed DID document late, independently of the TTLs above.

## Cache adapters

| Adapter | Status |
| --- | --- |
| `memory` — L1 in-process | Shipped, and the default |
| `redis` — L1 plus shared L2 | Shipped. Needs `REDIS_URL`. |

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

| Variable | Default | What it bounds |
| --- | --- | --- |
| `DID_CACHE_L1_TTL_SECONDS` | 300 | Staleness window for a changed DID record, per instance |
| `DID_CACHE_L2_TTL_SECONDS` | 900 | The same, in Redis |
| `STATUS_LIST_CACHE_L1_TTL_SECONDS` | 60 | Staleness window for a revocation, per instance |
| `STATUS_LIST_CACHE_L2_TTL_SECONDS` | 300 | The same, in Redis |

One lifetime is fixed by design:

| Lifetime | Value |
| --- | --- |
| A request proof | 60 seconds at most. It is bound to one request body and one service, and its nonce is accepted once. |
