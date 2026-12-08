---
id: design-decisions
title: Design Decisions (ADRs)
sidebar_label: Design Decisions
sidebar_position: 4
description: The architectural decisions behind HelixID and the reasoning recorded for each.
---

# Design Decisions

The `helixid` code repository keeps an append-only decision log. New dependencies, significant architectural decisions and deviations from the project constitution are recorded there, and entries are never deleted or modified.

This page summarizes the decisions that shape what you see in the API, as the code stands now. Some early decisions have since been replaced. They stay on this page, marked **Superseded** with what replaced them, because the reasoning is still part of the record. Later changes are recorded in the [`@helixid/core` changelog](https://github.com/helixid/helix-core/blob/main/CHANGELOG.md).

## Trust and cryptography

### Bitstring Status List for revocation

Revocation uses the W3C Bitstring Status List v1.0: a gzip-compressed, base64url-encoded bitstring. Each issuer DID has its own list, signed by that issuer. An issuer that holds its own key signs its own list; an unsigned current list is answered with 503 and read as revoked.

**Why:** privacy-preserving (verifiers cannot tell which credential is being checked from the index alone), cacheable (verifiers can hold the list and check without a per-credential call), and standard.

**Rejected:** a simple revocation registry listing revoked credential ids — it leaks which credentials have been revoked and requires a per-credential network call to check. See [Revocation](../concepts/revocation.md).

### Only `@noble/curves` and `@noble/hashes` for cryptography

These are the only libraries permitted for cryptographic operations in the JS/TS packages.

**Why:** audited, maintained, no native dependencies, tree-shakeable.

**Rejected:** Node's `node:crypto` built-ins — insufficient for Ed25519 signing in a browser-compatible SDK. `tweetnacl` — unmaintained.

:::note[As it stands today]
The rule still holds for signatures and hashing: the packages use the `@noble` family (`@noble/ed25519` and `@noble/hashes` in `@helixid/sdk-js`; those plus `@noble/curves` in `@helixid/core`). The one addition is the key store in `@helixid/core`, which encrypts the keys HelixID holds with AES-256-GCM from Node's built-in `crypto`. That code only ever runs on the server.
:::

### Agent wallet uses AES-256-GCM with PBKDF2

:::note[Superseded]
Agents do not use a wallet file. An agent's key is either held by HelixID or held by the agent itself and read through a signer. See [Key custody is a choice](#key-custody-is-a-choice) below. The original record follows.
:::

`AgentWallet` encrypts the private key at rest with AES-256-GCM, keyed via PBKDF2 (100,000 iterations, SHA-256, 32-byte output, 16-byte random salt), using Node's built-in `crypto`.

**Why:** no additional dependency; 100k PBKDF2 iterations adequately protect a local wallet file against offline brute force; AES-256-GCM is authenticated, so tampering with the file is detectable.

**Rejected:** argon2 — a stronger KDF, but requires a native addon, breaking the SDK's browser-compatibility goal. libsodium — an extra dependency for the same algorithm class.

### Key custody is a choice

`@helixid/core` 2.0.0 made the server hold every agent's key. `@helixid/core` 4.0.0 made custody a choice again, per agent and per service, and 5.0.0 made a Helix-held key the built-in default.

- **Helix-held key with Helix hosting.** The default on the hosted service, and preselected in its console. HelixID generates the key and stores it encrypted with AES-256-GCM. The agent signs through `POST /v1/agents/{did}/sign`, using `HelixCustodialSigner`. Agents and services set up this way are labelled `custody: helix` and are kept out of every conformance claim.
- **Own key.** The key is generated on the agent's host by `helix init`. HelixID only ever sees the public key. The agent signs locally with `EnvSigner`, and can host its DID document and card on its own domain. This is the conformant choice.
- **The open-source server** holds no agent keys. It supports only an agent-held key, defaults to it on Helix hosting, and refuses `keyCustody: 'helix'` and the `/sign` routes with 400 `CUSTODY_HELIX_UNAVAILABLE`.

**What it changes:** application code is the same in both. Only the line that builds the signer differs. A verifier accepts proofs from both.

**Consequences:** for a Helix-held key, HelixID is a custodian, and the key that encrypts the key store is a critical secret. See [Environment & Configuration](../self-hosting/configuration.md#key-custody).

**Replaces:** the agent wallet decision above.

### Helix never signs the first service visa

:::note[Superseded]
The first record here said there is no API delegation endpoint; a later version added `POST /v1/grants`, where Helix signed the root of a chain. That route is removed. What survives from both: a service visa (a grant, `DelegationCredential`) is signed by whoever delegates, and verifiers enforce chain integrity and scope subsetting from the chain the request carries.
:::

A chain starts in one of two ways:

- **At consent.** The user approves on Helix's consent page, and the service visa is signed with the user's own key.
- **With a hand-off.** An agent signs a service visa for another agent itself (`kyaos.handOff()`). It claims a status entry on its own list (`POST /v1/status-list/entries`), signs the service visa, and sends Helix a copy (`POST /v1/status-list/links`). Helix stores the copy only if the first service visa names the agent itself as `onBehalfOf`, with `issuerType: 'agent'`.

Every service visa says who it acts for (`onBehalfOf`) and who signed it (`issuerType`: `user` or `agent`). `POST /v1/grants/:id/hops` still adds a service visa under a stored one, for an agent whose key Helix holds.

**Why:** an issuer that signs the start of every chain is an authority over every chain. With the user or the agent signing, the chain's authority comes from the party that has it. Delegation also needs no issuer round trip at use time. See [Delegation](../concepts/delegation.md).

**As it stands today:** each service visa gets its own status-list entry. Revoking a service visa (`DELETE /v1/grants/:id`) revokes every service visa below it and leaves the ones above untouched.

### No identity credential

Since `@helixid/core` 5.0.0 an agent has no identity credential. An agent is its passport (its DID), its base visas (capability attestations), and the service visas given to it. It holds one `CapabilityAttestationCredential` per scope, signed by its account: the `controller` named in its DID document. Each base visa carries the agent's delegation depth limit (`maxDelegationDepth`, 0 to 5). Helix's own key signs no credential of an account's agent; it signs its own notices, such as revocation signals. See [Who Issues What](../concepts/two-issuer-model.md).

**Replaces:** the `AgentIdentityCredential` of `@helixid/core` 4.x, and before it the pair of `HelixAgentCredential` and `DelegationGrantCredential` with the service delegation-grant routes.

### Consent is one service visa, signed by the user, never renewed

Helix runs no end-user login. The service signs its user in and sends them to Helix's consent page with a single-use consent pass. The user sees the scopes asked for, can untick any of them, and picks how long the service visa lasts: 5 minutes, 1 hour, 1 day, 7 days, 30 days, or the service's own limit. Helix signs one service visa with a key it keeps for that user, valid exactly that long. When it ends, the agent asks again; there is no renewal. Withdrawing the consent revokes the service visa.

A consent request for a scope the agent holds no base visa for is refused (403 `CONSENT_GRANT_SCOPE_NOT_ALLOWED`).

**Replaces:** service-signed consent grants, and consent renewal (`POST /v1/consent/renewals`), both removed.

### A proof per request, not a presentation

Since `@helixid/core` 4.0.0 there are no Verifiable Presentations. An agent signs a KYA-OS request proof for each call and puts it in the MCP request's `_meta["org.kya-os/request-proof"]`, with the chain in `_meta["org.kya-os/delegation-chain"]` when it acts for someone. The proof is bound to one request body and one service, carries a nonce, and lives 60 seconds at most. The verifier accepts each nonce once.

**Why:** a presentation was a short-lived bearer credential: it could be presented again until it expired. A per-request proof cannot be reused for a second call or a different body.

**Replaces:** the Helix VP and its carriers (`X-Helix-VP`, `_meta["x-helix-vp"]`), and `POST /v1/vp/verify`.

### No session-token bridge

The API issues no session tokens. The route that issued them, `POST /v1/vp/verify`, went with the VP. Only `GET /v1/sessions/public-key` remains, serving a key generated when the process starts.

**Why:** a session token would carry the authority of one verified call to later calls. Each call carries its own proof instead.

### One agent registry, with no public or private split

There is one agent registry, run by Helix. An owner chooses "Make discoverable" when creating an agent (on by default) to list it there. Being listed gates no access: whether an agent or a service can be reached is up to the network it is hosted on. There is no service registry; an agent gets a service's URL from its user or its configuration and trusts the DID the service publishes at `/.well-known/mcp`.

### The verification claim, stated precisely

The property is "no synchronous call to the *issuer* asking it to vouch for this specific request." Verification does use the network. Corrected in August 2026 after a looser claim was found to be trivially falsifiable for `did:web`.

**As it stands today:** a service verifies each call in its own process. It reads the agent's DID document, Entity Card and status lists, and the HelixID API is not asked per call. `POST /v1/verify` exists for callers that want HelixID to run the same verifier. See [what verification does and does not depend on](../concepts/offline-verification.md).

## Platform and tooling

### Monorepo with pnpm workspaces + Turborepo

:::note[Superseded]
The monorepo has since been split into per-component repositories — see [Project Structure](../get-started/project-structure.md). The reasoning below is why it started as one, and the pnpm/Turborepo tooling still applies inside `helix-sdk-js`.
:::

**Why:** shared `helix-core` primitives are needed by both the API and the SDK. Turborepo ensures correct build order (`helix-core` before `helix-api` and `helix-sdk-js`) and enables remote caching for CI speed.

**Rejected:** separate repos with local `npm link` — too much synchronization overhead.

### Migration from npm to pnpm

**Why:** pnpm strictly bans phantom dependencies through its symlinked virtual store. In a repository designed around zero-trust and explicit boundaries, letting a workspace implicitly import a dependency it never requested is an architectural violation.

**Consequences:** workspace linking via `pnpm-workspace.yaml`, internal dependencies declared as `workspace:*`, and `pnpm-lock.yaml` in place of `package-lock.json`.

### Fastify as the HTTP framework

**Why:** schema-first, native TypeScript, JSON Schema on every route.

**Rejected:** Express — no built-in schema validation. Hono — less mature ecosystem for this use case.

### Prisma as the ORM

**Why:** type-safe queries, migration management, schema as code.

**Rejected:** Drizzle — considered, but Prisma's migration tooling is more mature. Raw `pg` — no type safety.

### Optional peer dependencies for framework adapters

`@helixid/mcp-middleware` declares `@modelcontextprotocol/sdk` and `@helixid/langchain` declares `@langchain/core` as **optional peers**. (The decision was recorded against `@helixid/mcp`, which has since been split into `@helixid/mcp-middleware` and `@helixid/mcp-server`.)

**Why:** the adapters are intentionally thin and structural. They should not force every HelixID install to pull MCP or LangChain dependencies, while applications using those frameworks still get explicit compatibility metadata.

**Rejected:** hard dependencies — bloats installs and couples unrelated packages. No dependency metadata at all — consumers need a compatibility signal.

## Storage

### SQLite by default, Postgres and Redis parked

:::note[Superseded — October 2026]
Both halves are no longer true in `@helixid/core` 3.0.0. Postgres is a shipped storage adapter and is the **default** when `HELIX_STORAGE_ADAPTER` is unset (changed 16 October 2026). A Redis-backed L2 cache is shipped behind `HELIX_CACHE_ADAPTER=redis`. See the next record. The original text follows.
:::

SQLite is the current default storage path, with in-memory L1 caching. Postgres storage and a Redis-backed L2 cache are **parked for future releases** and are not required for current runs.

Note that the decision log contains an earlier entry favouring a server-grade database on concurrency grounds — concurrent write safety matters for enrollment-token burning, which is a security operation needing ACID guarantees. That reasoning still stands for high-concurrency multi-request deployments; SQLite is the default because it makes self-hosting a single process with no external infrastructure. Size your storage choice to your write concurrency. See the [Roadmap](../roadmap.md).

### Postgres as the default adapter, behind storage drivers

`HELIX_STORAGE_ADAPTER` accepts `sqlite` or `postgres` and defaults to `postgres`; the default changed in `@helixid/core` on 16 October 2026. Each repository delegates to a per-backend storage driver, so the repository classes carry no backend branching.

**Why:** with SQLite as the silent default, a deployment or CI job that set a Postgres `DATABASE_URL` but forgot the adapter variable ran on SQLite without anyone noticing. Defaulting to Postgres makes that case fail at startup, asking for `DATABASE_URL`, instead of quietly running on the wrong backend. The driver pattern makes adding a backend a matter of one new driver per repository rather than a new branch in every method.

**Consequences:** SQLite remains fully supported and is still the simplest way to self-host — one process, no external infrastructure — but you must now ask for it with `HELIX_STORAGE_ADAPTER=sqlite`. Enrollment-token burning is the write that most needs real transactional guarantees; size your storage choice to your write concurrency.

**Caching:** in-process L1 is the default. `HELIX_CACHE_ADAPTER=redis` adds a shared L2 for DID records and for status lists that issuers signed themselves. See [Performance & Caching](./performance-and-caching.md).

## Related analyses

The code repository and the product architecture notes also carry supporting technical analyses — a DLT latency analysis, a "VCs vs. simple signing" comparison, and ADR-0001 on keeping the core DLT-agnostic. The last of these is why `did:key` and `did:web` are the zero-dependency defaults and `did:hedera` is an optional plugin: the core never requires a ledger. `DID_METHOD=hedera` is accepted by the server when [`@helixid/did-hedera`](../sdk/did-hedera.md) is installed alongside it.
