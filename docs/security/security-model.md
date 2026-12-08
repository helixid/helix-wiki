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
| **The agent's owner decides its scopes** | Only the owner decides which base visas (capability attestations) an agent holds and how deep it may delegate. | If agents could set their own scopes, identity and authorization would collapse into self-granted authority. |
| **Consent belongs to the user** | A user's approval is one service visa (a grant, `DelegationCredential`) for one agent at one service, signed with the user's key. Helix never signs the first service visa of a chain. | Someone else giving consent on the user's behalf, to services they have no relationship with. |
| **The service owns the decision** | Verification returns who is calling and with what scopes. The service's scope map decides whether that is enough for the tool. | A valid credential being treated as permission for anything. |
| **The issuer is not on the request path** | Verifying an agent from another organization reads its published DID document, Entity Card and status list. It never asks anyone whether to allow the request. | Every cross-organization call depending on the caller's identity provider being up and agreeing. |

## What verification enforces

The gate verifies each call in the service's own process. The verifier resolves the agent's DID document and card, and checks:

1. **The request proof** — the signature against the agent's DID public key
2. **Service binding** — the proof's audience must be this service's DID
3. **Request binding** — the proof covers this exact request body
4. **Freshness and replay** — the proof lives 60 seconds at most, and its nonce is accepted once
5. **The agent's base visas** — one per scope, signed by the agent's account
6. **The chain of service visas**, when one is carried — every service visa's signature, that none allows more than its parent, that the depth limit holds, and that the chain names this service
7. **Revocation**, for the base visas and for every service visa. An unreachable or malformed status list fails closed.

The effective scopes are the verified base visas ∩ the leaf service visa's allowed action ∩ the service's catalog.

## What it leaves to you

These are the service's, because they depend on your deployment and your threat model.

| Your responsibility | What happens if you skip it |
| --- | --- |
| **The scope map** | A tool you map to no scope is open to any verified caller. A tool you leave out of the map is refused. |
| **`requireDelegation` on tools that act for a user** | An agent can call the tool on its own base visas, without the user having been asked. |
| **A shared nonce store, with several instances** | The default store is in memory, per process. A proof replayed to a second instance inside its 60 seconds is not recognised there. |
| **Business policy** | A verified caller with the right scope is still not a business decision. Verified ≠ trusted. |
| **Transport security** | Serve the MCP endpoint over TLS. |

## Key custody

There are two ways to hold an agent's key.

| | Helix-held key | Own key |
| --- | --- | --- |
| Private key | Kept by HelixID, encrypted at rest | Kept by the agent; HelixID only ever sees the public key |
| Signing | `POST /v1/agents/{did}/sign`, through `HelixCustodialSigner` | Local, through `EnvSigner` |
| What can sign as the agent | Whoever holds the agent's API key, and whoever controls the HelixID server | Whoever holds the agent's private key |
| Conformance | Labelled `custody: helix` and kept out of every conformance claim. Verifiers still accept its proofs. | The conformant choice |

Where each is offered:

- **The hosted service** offers both. A Helix-held key with Helix hosting is the default for a new account and is preselected in the console; an account can change its default, and each agent or service can choose differently when it is created. It removes key distribution, storage and rotation from the agent process. The cost is the stronger property that only the agent itself could ever sign for it; the own-key choice keeps that property.
- **The open-source server** holds no agent or service keys through its custody routes. It defaults to an agent-held key on Helix hosting, and refuses `keyCustody: 'helix'` and every `/sign` route with 400 `CUSTODY_HELIX_UNAVAILABLE`. The one kind of key it does hold is the key it keeps for each user who gives consent.

### Admin key and API keys

The two servers authenticate operators differently.

- **The open-source server** has one admin key, `HELIX_ADMIN_API_KEY`, sent as `x-admin-api-key`. It is the only credential for administrative routes; a wrong or missing key gets 403 `ADMIN_AUTH_REQUIRED`. There are no accounts.
- **The hosted service** has no admin key. A person signs in to an account. An API key (`hak_...`, sent as `Authorization: Bearer`) belongs to exactly one agent or one service of that account, and works only for that one: an agent's key asks HelixID to sign as that agent and may move that agent's own key (`helix custody take`); a service's key asks HelixID to sign as that service and writes that service's audit. Every other account route needs a signed-in console session. Both are refused until the account's email is verified.

| Key | Held by | Compromise means |
| --- | --- | --- |
| Server signing key (`HELIX_SIGNING_KEY`) | A self-hosted HelixID server | An attacker can sign as that server's issuer: status lists and revocation signals, and base visas for every agent whose DID document names that issuer as its controller (every agent, on a server without accounts) |
| Admin API key (`HELIX_ADMIN_API_KEY`) | Operator tooling on a self-hosted server | An attacker can create agents and services, issue and revoke base visas and credentials, and read the audit log. On `@helixid/core`'s own server, which can hold keys, it can also sign as any agent whose key the server holds |
| An agent's API key (hosted) | That agent's process | An attacker can sign as that one agent, and move its key. The key cannot sign for another. |
| A service's API key (hosted) | That service's process | An attacker can write audit for that one service and, when HelixID holds its key, sign as it: consent requests, consent passes and signed answers. The key cannot sign for another. |
| Helix-held keys | The HelixID server, encrypted at rest with AES-256-GCM under one key-encryption key (`HELIX_KEY_STORE_KEK`, else `HOSTED_KEY_ENCRYPTION_KEY`) | An attacker holding both the database and that key can sign as every agent and service whose key the server holds, and as every user it keeps a consent key for |
| An agent's own key | The agent's host (`signing-key.env`, read through `HELIX_SIGNING_KEY`) | An attacker can sign as that one agent, until its key is revoked |
| Session secret (`SessionManager`, HS256) | Your application, only if it uses the SDK's `SessionManager` | Anyone who can verify a token can also mint one. The HelixID API issues no session tokens. |

:::warning[Set `HELIX_KEY_STORE_KEK` on a self-hosted server]
If neither `HELIX_KEY_STORE_KEK` nor `HOSTED_KEY_ENCRYPTION_KEY` is set outside production, the server generates a random key-encryption key for the life of the process, and production refuses to start without one. Every key stored under it, including the users' consent keys, becomes unreadable after a restart. Set it explicitly, keep it in a secret manager, and back it up separately from the database.
:::

:::danger[`POST /v1/enrollment-tokens` is an open endpoint]
On the open-source server and on `@helixid/core`'s own server, `POST /v1/enrollment-tokens` has no authentication check. Anyone who can reach the API can create a token naming any scopes, and the token onboards an agent with those scopes (`POST /v1/agents` with an `enrollmentToken`, or the legacy `POST /v1/onboard`). That onboarding path generates the agent's key on the server and keeps it under `HOSTED_KEY_ENCRYPTION_KEY`. Do not expose this route beyond the network your operators use; create agents through `POST /v1/agents` with the admin key and `helix init` instead. The hosted service does not serve this route.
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
- **HelixID does not sign for a revoked agent.** Revoking an agent revokes its base visas and every service visa it issued, and deactivates its DID.

### Proofs and tokens

- **A request proof is short-lived and single-use.** It lives 60 seconds at most, is bound to one request body and one service, and its nonce is accepted once.
- **Revocation is checked at verification.** A revoked base visa or a revoked service visa refuses the call. A status list that cannot be read, or that its issuer has not signed, counts as revoked.
- **Enrollment tokens are single-use.** Every token is burned on first use, and a second attempt is rejected.

### Delegation

- **Delegation never increases authority.** A service visa may allow only what its parent allows, or less.
- **Delegation depth is explicit and enforced.** `maxDelegationDepth` is a whole number from 0 to 5 and defaults to `0` — delegation is impossible unless the agent's owner explicitly allows it. Every base visa carries it.
- **Consent never increases authority.** A consent request for a scope the agent holds no base visa for is refused (403 `CONSENT_GRANT_SCOPE_NOT_ALLOWED`). A service visa is intersected with the agent's own base visas on every call, and is valid only at the service it names.
- **A consent is never renewed.** One service visa per consent, valid exactly as long as the user chose. When it ends, the agent asks again.
- **A broken parent breaks the chain.** If any service visa in the chain is expired, revoked, tampered with or invalidly signed, the call is refused.

### Operational

- **Nothing sensitive appears in logs.** Private keys and plaintext credentials must never appear in log output, error messages, or audit entries.
- **No security test may be skipped.** Tests under the security suite may not be marked skip, todo, or `xit`.

## Audit log contract

Every security-relevant event must produce an audit entry. This is a correctness requirement on par with tests — a missing entry for one of these events is treated as a bug with the same priority as a failing security test.

Entries are typed KYA-OS audit events. Each has an `eventType`, an `action` (`category` and `name`), an `outcome` (`succeeded`, `failed`, `denied`, `challenged` or `unknown`), an `occurredAt` time, a `correlationId`, and details for its family. Every event enters through the recorder, which assigns its sequence and signs a receipt. An event with an unknown member is refused, never trimmed. `AUDIT_LOG_DESTINATION` also echoes each event as one JSON line to stdout, a file, or both.

### Always logged

| What happened | `eventType` | `action` |
| --- | --- | --- |
| Enrollment token created | `credential.required` | `enrollment` / `token_generated` |
| Enrollment token consumed | `credential.verified` | `enrollment` / `token_consumed` |
| Expired enrollment token refused | `credential.failed` | `enrollment` / `token_rejected` |
| Agent onboarded | `credential.verified` | `onboarding` / `agent_onboarded` |
| DID created, service endpoint added or removed, DID deactivated | `configuration.changed` | `did` / `created`, `add_service_endpoint`, `remove_service_endpoint`, `deactivated` |
| Service enrolled | `configuration.changed` | `service` / `enrolled` |
| Credential issued or renewed | `delegation.issued` | `credential` / `issued`, `renewed` |
| Credential revoked, and each service visa below it | `delegation.revoked`, `delegation.cascade_revoked` | |
| Consent asked, approved, declined | `consent.requested`, `consent.approved`, `consent.denied` | |
| Consent withdrawn | `delegation.revoked`, reason `consent_withdrawn` | |
| Custody chosen, subject activated, agent revoked, key retired or shredded | `configuration.changed` | `custody` / `chosen`, `activated`, `agent_revoked`, `key_retired`, `key_shredded` |
| Key rotated, custody changed, key revoked | `key.rotated` | `changed`, `rotated`, `key_revoked` |
| Custodial signature made or refused | `proof.generated`, `proof.rejected` | `custodial_signature` |
| User DID challenge issued and verified | `credential.required`, `credential.verified` | `challenge` / `user_verification` |
| Status list published or submitted by its issuer | `configuration.changed` | `status_list` / `published`, `submitted` |
| Revocation signal that could not be delivered | `delegation.revoked`, outcome `failed` | `revocation_signal` |

On the hosted service, ending a connection is a `delegation.revoked` event; when it ends because its agent was revoked, the reason is `agent_revoked`.

Only an expired enrollment token is audited when refused; an unknown or already-used token is refused without an event.

### Never logged

- Private keys, agent, user or issuer
- Credentials or tool arguments in plaintext — events carry references and digests
- Database connection strings
- Enrollment token raw values — events carry a reference derived from the token's hash
- Tool names, unless the service turns them on (`includeToolNames`)

On the service side, the gate sends its own audit: every decision, allowed or refused, including callers it could not identify. There is no audit set-up step. It needs the service's API key in `HELIX_API_KEY`; without it, audit is off and the gate says so at startup. By default (`best-effort`) a failed audit write logs a warning and the tool call still runs; `required` refuses to run the tool without an audit receipt, and `buffered` keeps events in a durable outbox until they are delivered.

## Best practices for operators

The highest-leverage things to get right in production:

- **Key custody.** Never store server, agent or API keys in plaintext in source control, environment files committed to Git, or logs. Use a KMS, an HSM, or at minimum encrypted-at-rest secret storage with IAM-scoped access.
- **Open routes.** On a self-hosted server, keep `POST /v1/enrollment-tokens` off the public network (see [Key custody](#key-custody)).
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
