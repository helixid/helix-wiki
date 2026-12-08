---
id: security-model
title: Security Model
sidebar_label: Security Model
sidebar_position: 1
description: Trust boundaries, key custody, what HelixID enforces, what it leaves to you, and operator best practices.
---

# Security Model

HelixID makes trust decisions on behalf of autonomous software in production systems. This page covers what it guarantees, what it deliberately leaves to you, and what to get right when operating it.

:::note[Scope of this page]
The code repository is the source of truth for threat-model detail. This page covers the architectural security properties a HelixID operator needs to reason about.
:::

## Trust boundaries

| Boundary | Guarantee | What breaks without it |
| --- | --- | --- |
| **The agent's owner decides its scopes** | Only the owner decides what an agent is attested for and how deep it may delegate. | If agents could set their own scopes, identity and authorization would collapse into self-granted authority. |
| **Consent belongs to the user** | A user's approval is a grant for one agent at one service. | Someone else granting consent on the user's behalf, to services they have no relationship with. |
| **The service owns the decision** | Verification returns who is calling and with what scopes. The service's scope map decides whether that is enough for the tool. | A valid credential being treated as permission for anything. |
| **The issuer is not on the request path** | Verifying an agent from another organization reads its published DID document, Entity Card and status list. It never asks anyone whether to allow the request. | Every cross-organization call depending on the caller's identity provider being up and agreeing. |

## What verification enforces

The gate verifies each call in the service's own process. The verifier resolves the agent's DID document and card, and checks:

1. **The request proof** — the signature against the agent's DID public key
2. **Service binding** — the proof's audience must be this service's DID
3. **Request binding** — the proof covers this exact request body
4. **Freshness and replay** — the proof lives 60 seconds at most, and its nonce is accepted once
5. **The agent's credentials** — the attestations on its Entity Card
6. **The grant**, when one is carried — every hop's signature, that no hop allows more than its parent, and that the chain names this service
7. **Revocation**, for the credentials and for every hop. An unreachable or malformed status list fails closed.

The effective scopes are the verified attestations ∩ the leaf hop's allowed action ∩ the service's catalog.

## What it leaves to you

These are the service's, because they depend on your deployment and your threat model.

| Your responsibility | What happens if you skip it |
| --- | --- |
| **The scope map** | A tool you map to no scope is open to any verified caller. A tool you leave out of the map is refused. |
| **`requireDelegation` on tools that act for a user** | An agent can call the tool on its own attestations, without the user having been asked. |
| **A shared nonce store, with several instances** | The default store is in memory, per process. A proof replayed to a second instance inside its 60 seconds is not recognised there. |
| **Business policy** | A verified caller with the right scope is still not a business decision. Verified ≠ trusted. |
| **Transport security** | Serve the MCP endpoint over TLS. |

## Key custody

There are two ways to hold an agent's key, and both are supported.

| | Helix-held key (default) | Own key |
| --- | --- | --- |
| Private key | Kept by HelixID, encrypted at rest | Kept by the agent; HelixID only ever sees the public key |
| Signing | `POST /v1/agents/{did}/sign`, through `HelixCustodialSigner` | Local, through `EnvSigner` |
| What can sign as the agent | Whoever holds the agent's API key, and whoever controls the HelixID server | Whoever holds the agent's private key |

A new account uses the Helix-held key with Helix hosting by default. It removes key distribution, storage and rotation from the agent process. The cost is the stronger property that only the agent itself could ever sign for it; the own-key choice keeps that property.

| Key | Held by | Compromise means |
| --- | --- | --- |
| Server signing key (`HELIX_SIGNING_KEY`) | A self-hosted HelixID server | An attacker can issue credentials and sign status lists as that server's issuer |
| Admin API key (`HELIX_ADMIN_API_KEY`) | Operator tooling on a self-hosted server | An attacker can create agents, issue grants and revoke credentials, and ask the server to sign for **any agent whose key it holds** |
| An agent's API key | That agent's process | An attacker can sign as that one agent. An API key is tied to one agent or one service; it cannot sign for another. |
| A service's API key | That service's process | An attacker can write audit for that one service. Nothing else. |
| Helix-held agent and service keys | The HelixID server, encrypted at rest with AES-GCM under one key-encryption key (`HELIX_KEY_STORE_KEK`) | An attacker holding both the database and that key can impersonate every agent and service whose key the server holds |
| An agent's own key | The agent's host (`signing-key.env`, read through `HELIX_SIGNING_KEY`) | An attacker can sign as that one agent, until its key is revoked |
| Session secret (`JWT_SECRET`, HS256) | Every verifier sharing it | Anyone who can verify a token can also mint one |

:::warning[Set `HELIX_KEY_STORE_KEK` on a self-hosted server]
If the key-encryption key is not set outside production, the server generates a random one for the life of the process. Every Helix-held key stored under it becomes unreadable after a restart. Set it explicitly, keep it in a secret manager, and back it up separately from the database.
:::

Keep API keys and the admin key on the server side of your own backends, never in an agent's prompt, tool configuration or client bundle.

## Time and staleness

- **Status-list caching.** A status list may be cached, by the service's verifier and by anything between the list and the verifier. That bounds use-after-revocation. See [Revocation](../concepts/revocation.md#cache-staleness-is-the-real-operational-parameter).
- **Clocks.** A request proof lives 60 seconds at most, and credential validity windows are checked against the clock. Keep issuers, agents and services reasonably synchronized.

## Security axioms

The project holds a set of non-negotiable axioms. No user story, implementation shortcut, or external request overrides them. They are worth knowing as an operator, because they tell you what the system will never do.

### Key handling

- **A private key is never returned to a caller.** No endpoint discloses key material. With a Helix-held key, the server signs and returns only the signature.
- **An own key never reaches HelixID.** `helix init` generates the key on the agent's host and sends only the public key. A request that carries private key material is refused.
- **HelixID does not sign for a revoked agent.**

### Proofs and tokens

- **A request proof is short-lived and single-use.** It lives 60 seconds at most, is bound to one request body and one service, and its nonce is accepted once.
- **Revocation is checked at verification.** A revoked credential or a revoked hop refuses the call.
- **Enrollment tokens are single-use.** Every token is burned on first use, and a second attempt is rejected.

### Delegation

- **Delegation never increases authority.** A hop may allow only what its parent allows, or less.
- **Delegation depth is explicit and enforced.** `maxDelegationDepth` defaults to `0` — delegation is impossible unless the agent's owner explicitly allows it.
- **Consent never increases authority.** A grant is intersected with the agent's own attestations on every call, and is valid only at the service it names.
- **A broken parent breaks the chain.** If any hop is expired, revoked, tampered with or invalidly signed, the call is refused.

### Operational

- **Nothing sensitive appears in logs.** Private keys and plaintext credentials must never appear in log output, error messages, or audit entries.
- **No security test may be skipped.** Tests under the security suite may not be marked skip, todo, or `xit`. CI enforces this, and a skipped security test is a build failure.

## Audit log contract

Every security-relevant event must produce an audit entry. This is a correctness requirement on par with tests — a missing entry for one of these events is treated as a bug with the same priority as a failing security test.

### Always logged

| Event | Required fields |
| --- | --- |
| Bootstrap token generated | `tokenIdHash`, `agentName`, `requestedScopes`, `expiresAt` |
| Bootstrap token consumed | `tokenIdHash`, `agentDid`, `timestamp` |
| Bootstrap token rejected | `tokenIdHash`, `reason`, `timestamp` |
| DID deactivated | `did`, `reason`, `timestamp` |
| VC issued | `vcId`, `subjectDid`, `subjectType`, `privilegeScopes`, `expiresAt`, `statusListIndex` |
| VC revoked | `vcId`, `revokedBy`, `timestamp` |
| VC renewed | `oldVcId`, `newVcId`, `timestamp` |
| Challenge issued | `challengeId`, `did`, `purpose`, `expiresAt` |
| Challenge verified | `challengeId`, `did`, `purpose`, `success` |
| Challenge rejected | `challengeId`, `reason`, `timestamp` |
| User DID verified | `userDid`, `timestamp` |
| Status list updated | `listId`, `index`, `newBitValue`, `timestamp` |

### Never logged

- Private keys, agent or issuer
- Raw VC payloads in plaintext
- Database connection strings
- Bootstrap token raw values after generation — log the `tokenIdHash` only

On the service side, the gate sends its own audit: every decision, allowed or refused. There is no audit set-up step. It needs the service's API key in `HELIX_API_KEY`. A failed audit write logs a warning and the tool call still runs.

Entries are structured JSON — one single-line object per entry, with an ISO 8601 `timestamp`, an `event`, a `requestId`, and event-specific fields.

## Best practices for operators

The highest-leverage things to get right in production:

- **Key custody.** Never store server, agent or API keys in plaintext in source control, environment files committed to Git, or logs. Use a KMS, an HSM, or at minimum encrypted-at-rest secret storage with IAM-scoped access.
- **Revocation caches.** Configure reasonable TTLs. Over-aggressive caching leads to use-after-revocation.
- **Policy checks.** Treat authorization rules as security-critical code; review and test them with the same rigor as application logic.
- **Delegation depth.** Set `maxDelegationDepth` explicitly on every agent. The default is conservative; do not disable the check.
- **Clock skew.** Ensure reasonable clock synchronization — credential expiration checks depend on it.
- **Audit ingestion.** Treat audit logs as append-only evidence. Do not rely on a single datastore as the sole audit trail.
- **Subscribe to advisories.** Watch the repository with "Releases and security advisories" enabled, or subscribe to the [Security Advisories feed](https://github.com/helixid/helixid/security/advisories).

## Supported versions

Packages are versioned independently. Security patches are provided for the **latest release of each package only**. A formal supported-versions table with long-term branches has not been published yet.

If you run HelixID in production on a pinned older release and need backport guidance, get in touch — see [Reporting a Vulnerability](./reporting-a-vulnerability.md).

## Development-only paths

- **`allowLoopbackHttp`** on the verifier — also reads `http:` URLs on loopback hosts, for a `did:web` on `127.0.0.1`. Development only.
- **`DID_METHOD=key`** — convenient locally because nothing has to be hosted, but a `did:key` cannot rotate. Use `did:web` or `did:hedera` for anything long-lived.

`HEDERA_E2E_TESTNET=true` allows end-to-end tests to write to Hedera testnet, and must never be set in standard CI.
