---
id: http-api
title: HTTP API
sidebar_label: HTTP API
sidebar_position: 8
description: The HelixID HTTP routes — agents and key custody, services, consent, service visas, verification, credentials, status lists, revocation, registry, audit, the OAuth authorization server for MCP clients, and the hosted service's connections.
---

# HTTP API

Routes of [`@helixid/core`](./core.md) **6.0.1**, as the open-source server [`helixid`](https://github.com/helixid/helixid) mounts them.

The hosted API is at `https://api.helixid.dev`. It serves most core routes and adds its own; see [The hosted API](#the-hosted-api). For a self-hosted server the base URL is whatever you set as `API_BASE_URL`; a local server usually runs at `http://localhost:3000`.

## Authentication

**Self-hosted server.** There is one credential: the operator's admin key, sent as the `x-admin-api-key` header. It must equal `HELIX_ADMIN_API_KEY`. A missing or wrong key returns `403 ADMIN_AUTH_REQUIRED`. The audit routes also accept the same key as `Authorization: Bearer <key>`. The admin key is all-or-nothing: anyone holding it can create agents and services, issue and revoke credentials, and read the audit log. There are no accounts.

**Hosted API.** Send an API key as `Authorization: Bearer <key>`. An API key is tied to one agent or one service. There are no account-wide keys and no admin key. An API key works only for its own agent or service: an agent's key on `POST /v1/agents/:did/sign` and on that agent's own custody routes (`GET /v1/agents/:did/custody`, the custody change and `/custody/finalize`); a service's key on `POST /v1/services/:did/sign` and on audit submission. Every other account route needs a signed-in console session; an API key there gets `403 API_KEY_NOT_ALLOWED`. A missing or unknown key returns `403 ACCOUNT_AUTH_REQUIRED`, and an account whose email is not verified gets `403 EMAIL_NOT_VERIFIED`.

**Signed requests.** Some routes take no key at all. The caller signs the request with its own DID key instead: a compact EdDSA JWS whose header `typ` names the request kind, over `{ iss, aud, iat, jti, ... }`. `iss` is the signer's DID, `aud` is the route's full URL, `iat` must be within 300 seconds of the server's clock, and each `jti` is accepted once. The server checks the signature against the signer's public DID document. The consent, hand-off, revocation and key-revocation routes work this way, on both the self-hosted and the hosted API.

**Open routes.** These check no key on the self-hosted server: `GET /health`, the DID document, Entity Card and key-set routes, `GET /.well-known/did.json`, `GET /v1/dids/:did`, `GET /v1/vcs/:vcId` and `/status`, `GET /v1/status-list/:listId` and `/unsigned`, `PUT /v1/status-list/:listId` (checked by the issuer's proof), `POST /v1/verify`, `GET /v1/sessions/public-key`, `GET /v1/events/revocations`, `GET /agent/registry/:did`, `GET /v1/consent/requests/:id`, the consent page, the enrollment routes that `helix init` calls (the token is the authority), `POST /v1/onboard`, `POST /v1/challenges` and `POST /v1/challenges/:challengeId/verify`, and `POST /v1/enrollment-tokens`.

:::caution[`POST /v1/enrollment-tokens` is an open endpoint]
The route checks no key, even though a token decides an agent's name, scopes and delegation depth, and redeeming it creates the agent. Anyone who can reach the API can mint one. Before exposing a self-hosted API, block this path at your gateway or restrict it to your operators' network.
:::

## Health and discovery

| Method | Path | Auth | Response |
| --- | --- | --- | --- |
| `GET` | `/health` | Open | `status`, `version`, `environment`, `storageAdapter`, `database`, `cacheAdapter`, `didMethod`, `issuerDid`. |
| `GET` | `/.well-known/did.json` | Open | The server's issuer DID document, when the issuer is `did:web:<DID_DOMAIN>`. Otherwise `404 DID_NOT_FOUND`. |
| `GET` | `/<kind>/<id>/did.json` | Open | The DID document for `did:web:<DID_DOMAIN>:<kind>:<id>`. `<kind>` is `accounts`, `agents` or `services`. |
| `GET` | `/<kind>/<id>/card.json` | Open | The Entity Card for that DID. An agent's card lists its capabilities from its active base visas (capability attestations, `CapabilityAttestationCredential`). |
| `GET` | `/<kind>/<id>/jwks.json` | Open | The DID's keys as a JWK Set, with their validity. |
| `GET` | `/.well-known/kya-os-card.json` | Open | The Entity Card of `did:web:<DID_DOMAIN>`, the bare host, when there is one. |

These routes are how `did:web` DIDs hosted by this server resolve. A verifier reads them directly; it needs no key. The DID document, card and key-set routes are served with `Cache-Control: public, max-age=300`, and `/.well-known/did.json` with `max-age=3600`. A deactivated DID answers `410 DID_DEACTIVATED`.

## DIDs

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/dids` | `authorize` (action `create`) | `publicKeyHex` (64 hex chars), `subjectType` (`agent` or `user`), optional `domains` (up to 10 `https://` URLs). | `201` with `id`, `subjectType`, `controller`, `publicKey`, `hederaTransactionId`, `didDocument`. |
| `GET` | `/v1/dids/:did` | Open | DID path param, optional `?live=true`. | The DID document. `410 DID_DEACTIVATED` if deactivated. |
| `POST` | `/v1/dids/:did/services` | `authorize` (action `update`) | `id`, `type`, `serviceEndpoint` (`https://` URL). | Updated DID document. |
| `DELETE` | `/v1/dids/:did/services/:endpointId` | `authorize` (action `update`) | DID and endpoint id path params. | Updated DID document. |
| `POST` | `/v1/dids/:did/deactivate` | `authorize` (action `deactivate`) | DID path param. | `{ did, deactivated: true }`. Permanent. |

The `:did` param accepts `did:key`, `did:web`, and `did:hedera` identifiers. Which method `POST /v1/dids` mints is set by `DID_METHOD`. With `DID_METHOD=web`, a `user` DID is refused: users are `did:key` only.

The write routes call an `authorize(request, action)` function that the server passes in; without one they compare `x-admin-api-key` with an admin key the server passes in. The open-source server passes neither, so on `helixid` every DID write answers `403 ADMIN_AUTH_REQUIRED`. Agents and services get their DIDs from the routes below.

## Agents and key custody

The open-source server holds no agent keys. Every agent created through `POST /v1/agents` holds its own key: the server returns an enrollment token, and `helix init` generates the key on the agent's host and registers only the public key. A request with `keyCustody: "helix"`, and every call to `/sign`, is refused with `400 CUSTODY_HELIX_UNAVAILABLE`. A request that carries private key material anywhere in its body is refused with `400`.

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/agents` | **admin** | `name`, optional `scopes`, `requestedDomains`, `maxDelegationDepth` (0–5, default `0`), `expiry` (whole days the enrollment token lasts; default 24 hours), `discoverable` (default `true`), and the custody choice: `keyCustody` (`self`), `didHosting` (`helix` or `own`), `did` (your own `did:web`, with `own`). | `201` with the agent's custody view (`did`, `name`, `keyCustody`, `didHosting`, `status`, `kid`, `keys`, …), plus `enrollmentToken` and `enrollmentExpiresAt`. |
| `POST` | `/v1/agents/enroll/challenge` | Enrollment token | `enrollmentToken`. | `{ did, kid, nonce, keyCustody, didHosting, name, didDocumentUrl, cardUrl }`. Step 1 of `helix init`. |
| `POST` | `/v1/agents/enroll` | Enrollment token | `enrollmentToken`, `publicKeyJwk`, `kid`, `signature` (over the nonce). Nothing else. | `201` with the agent. Step 2 of `helix init`. With Helix hosting the agent is active at once. |
| `POST` | `/v1/agents/:did/activate` | **admin**, or the enrollment token in the body | None. | The agent, active. For `didHosting: "own"`, the server first checks that your `did.json` and `card.json` resolve (`422 DID_DOCUMENT_UNRESOLVED` if not). |
| `GET` | `/v1/agents/:did/custody` | **admin** | None. | The agent's custody record: how its key is held, its keys, its status. |
| `POST` | `/v1/agents/:did/keys/rotate` | **admin**, or `currentKeyProof` signed by the current key | `publicKeyJwk`, `kid`, optional `overlapSeconds`. | The agent with both keys listed for the overlap window (`KEY_ROTATION_OVERLAP_SECONDS`). |
| `POST` | `/v1/agents/:did/custody` and `/custody/finalize` | **admin** | Custody change, or `{ force }` to end a rotation's overlap. | The agent. |
| `POST` | `/v1/agents/:did/keys/revoke` | **admin**, or `request`: a key-revocation request (`typ` `kya-os-key-revocation+jwt`) signed by an ancestor issuer of the agent's delegations | `kid`, optional `request`. | The agent without that key. The agent itself can never revoke its own key this way. |
| `POST` | `/v1/agents/:did/keys/recover` | Open | None. | Always `501 KEY_RECOVERY_UNAVAILABLE`. |
| `POST` | `/v1/agents/:did/revoke` | **admin** | None. | The agent plus `revokedAttestations`, `revokedLinks`, `didDeactivated`. |
| `POST` | `/v1/agents/:did/sign` | — | — | Refused on the open-source server: `400 CUSTODY_HELIX_UNAVAILABLE`. |
| `POST` | `/v1/owners` | **admin** | `name`, optional `publicKeyJwk`, `kid`, custody choice. | `201` with an owner key that can sign base visas. |
| `GET` | `/v1/custody/defaults` | **admin** | None. | `{ custody: { defaultKeyCustody: "self", defaultDidHosting: "helix" }, source: "account" }` on the open-source server. |
| `GET` | `/v1/conformance/report` | **admin** | None. | The conformance claim set, and which subjects it excludes. |

The `/activate`, `/sign`, `/custody`, `/custody/finalize`, `/keys/rotate` and `/keys/revoke` routes exist for `/v1/services/:did/…` and `/v1/owners/:did/…` too.

**Revoking an agent** revokes every active base visa it holds and every service visa (delegation link, `DelegationCredential`) it issued, with every service visa below them, and then deactivates its DID. The server stops serving its DID document and card (`410`), refuses service visas to it, and signs nothing more for it. It cannot be undone. It is audited as `configuration.changed` with action `agent_revoked`.

**Discoverable.** `discoverable` (default `true`) decides whether the agent is listed in the Helix agent registry once it is active. It gates no access. Because the open-source server holds no agent key, it cannot register the agent itself: it logs that the agent's holder must register it with the SDK. See [Registry](#registry).

**Enrollment tokens (legacy onboarding).** These routes predate the custody routes and remain:

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/enrollment-tokens` | **Open** | `agentName`, `requestedScopes`, optional `requestedDomains`, `expiry` (whole days; omitted or `null` means no expiry), `maxDelegationDepth` (0–5, default `0`). | `201` with `{ token, expiresAt? }`. The token looks like `enroll:<24 hex>`. |
| `POST` | `/v1/onboard` | Enrollment token | `enrollmentToken`, optional `domains`. | `201` with `{ agentDid, vcId }`. `vcId` is the first base visa's id, absent with no scopes. |
| `POST` | `/v1/agents` with `enrollmentToken` in the body | Enrollment token | `enrollmentToken`, optional `domains`. | `201` with `{ agentDid, attestations }`. |

Redeeming a token this way is the exception to "the server holds no agent keys": the server generates the agent's key itself and keeps it encrypted under `HOSTED_KEY_ENCRYPTION_KEY`. See [Environment & Configuration](../self-hosting/configuration.md#key-custody).

## Agent credentials

An agent has no identity credential. It is its passport (its DID), its base visas (one per scope, each carrying its `maxDelegationDepth`), and the service visas given to it.

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `GET` | `/v1/agents/:did/credentials` | **admin** | None. | `{ agentDid, attestations, hops }`: the server's copy of everything issued to the agent. |
| `POST` | `/v1/agents/:did/attestations` | **admin** | `{ capability, validUntil? }`, signed by the agent's controller; or `{ attestation }`, one an owner signed with the SDK, verified and then kept. | `201` with `{ attestation }`. |
| `DELETE` | `/v1/agents/:did/attestations/:capability` | **admin** | Scope, URL-encoded. | `{ agentDid, capability, revokedVcIds }`. |

## Services

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/services` | **admin** | `name`, `domain`, `requiredScopes`, optional `description`, `framework`; for a service that holds its own key, `keyCustody: "self"`, `publicKeyJwk`, `kid` and `didHosting`. | `201` with the service and its DID. |

A service's DID names it as the `audience` of every request proof, and every service visa for the service names it as its target. Its DID document carries a `#helix` service entry (type `HelixIdService`) naming the HelixID API its consent requests go to. A service that holds its own key signs its own consent requests. A body without `keyCustody` or `didHosting` takes the older path: the server generates the service's key and keeps it encrypted under `HOSTED_KEY_ENCRYPTION_KEY`.

## Consent

A user gives an agent a service visa at Helix's consent page. The service signs its user in, signs a consent request, and sends the user to the page with a consent pass. HelixID runs no end-user login. See [Delegation & Service Visas](../concepts/delegation.md).

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/consent/requests` | Signed by the service (`helix-consent-request+jwt`) | `{ request }`. Claims: `grant` (the unsigned root service visa: invoker, `invocationTarget` = the service, `allowedAction`, `validUntil`), `serviceUserId`, optional `display`, `returnUrl`, `challengeRef`, `reuseLiveGrant`. | `201` with `{ id, authorizationUrl, resultUrl, expiresAt, status }`. |
| `GET` | `/v1/consent/requests/:id` | Open (the id is unguessable) | None. | `{ id, status, expiresAt, consentId?, hop? }`. `status` is `pending`, `approved`, `denied` or `expired`; `hop` is the service visa once approved. |
| `POST` | `/v1/consent/grants` | Signed by the agent or the service (`helix-consent-lookup+jwt`) | `{ request }`. | `200` with `{ grants }`: live service visas only, newest first. |
| `POST` | `/v1/consent/challenges` | Signed by the agent (`helix-consent-lookup+jwt`) | `{ request }` with `serviceDid`, `challengeRef`. | The consent request the service made for that challenge, as `GET /v1/consent/requests/:id` answers. `404 CONSENT_REQUEST_NOT_FOUND` until the service made one. |
| `POST` | `/v1/consent/withdrawals` | Signed by the service or the agent (`helix-consent-withdrawal+jwt`) | `{ request }` with `consentId`. | `{ consentId, userDid, revoked }`. The service visa and every service visa below it are revoked. |
| `POST` | `/v1/consent/keys/shred` | **admin** | None. | `{ shredded }`. Runs the user-key shred job now. |
| `GET` | `/consent/:id?pass=<jws>` | Consent pass | A pass the service signed (`helix-consent-pass+jwt`, at most 120 seconds, used once). | The consent page (HTML). The pass starts a page session (cookie) and redirects to the page without it. Without a pass or a session: `403`, a page that says to start at the service. |
| `POST` | `/consent/:id/approve`, `/consent/:id/deny` | Page session | Form posts from the page only. | `303` to the service's `returnUrl` with `?consent=approved` or `denied`, or a short HTML page. |

In the agent's signed lookups (`POST /v1/consent/grants` and `POST /v1/consent/challenges`), the agent names the person it acts for by its own id for them, `appUserId`. From core 6.1.0; `forUser`, its earlier name, is still read. Both with different values are refused with `400 CONSENT_REQUEST_INVALID`. Helix keeps only a salted hash of the value, so a service visa filed under `forUser` is found under `appUserId` and the other way round. `serviceUserId`, the service's own id for its user, is unchanged.

The consent request is refused with `403 CONSENT_GRANT_SCOPE_NOT_ALLOWED` when it asks for a scope the agent holds no active base visa for. The check is skipped for an agent this server did not onboard. A request from a service the server does not know is refused with `403 CONSENT_SERVICE_UNKNOWN`.

On the page the user picks how long the service visa lasts (5 minutes, 1 hour, 1 day, 7 days, 30 days, or the service's own limit) and can untick requested scopes. Approving signs one service visa with the user's own `did:key`. A service visa is never renewed: when it ends, the agent asks again.

## Service visas

A delegation chain is a list of signed service visas. HelixID never signs the first one. A chain starts at consent, where the user's key signs it, or with a hand-off an agent signs itself, of which the server keeps a copy. See [Delegation & Service Visas](../concepts/delegation.md).

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/status-list/entries` | Signed by an agent this server knows (`helix-status-entry+jwt`), or **admin** with `issuer` | `{ request }` or `{ issuer }`. | `201` with a status entry on the signer's own list, for a service visa it is about to sign. |
| `POST` | `/v1/status-list/links` | Signed by the service visa's issuer (`helix-link-copy+jwt`) | `{ request }` with claim `link`. | `201 { id, stored: true }`, or `200 { stored: false }` when the same copy is already kept. |
| `POST` | `/v1/grants/:id/hops` | **admin** | `invoker`, `allowedAction`, optional `caveats`, `validUntil`. | `201` with `{ hop, chain }`: a new service visa under stored service visa `:id`, signed as that service visa's invoker. Works only when the server holds the invoker's key. |
| `GET` | `/v1/grants/:id/chain` | **admin** | Service visa id. | `{ chain }`: the stored chain, root to leaf, that ends at `:id`. |
| `DELETE` | `/v1/grants/:id` | **admin** | Service visa id. | `{ revokedVcIds }`. Revokes the service visa and every service visa below it. |

A hand-off is the agent's own work: it claims an entry on its own status list, signs the service visa with its key, and sends the server the copy. A copy is kept only when it verifies, the signer is the issuer, the entry was handed out on the issuer's own list and not used, and a first service visa names the agent itself as `onBehalfOf` with `issuerType: "agent"`. A service visa under another must not widen it, must stay within the depth limit, and must name an active parent delegated to its issuer. Every service visa carries `onBehalfOf` and `issuerType` (`user` or `agent`).

## Verification

A service normally verifies in its own process, with the gate in [`@helixid/mcp-middleware`](./mcp.md). This route runs the same verifier for callers that do not run the SDK. It reads no database: only the artifacts it is given, public DID documents, status lists and cards.

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/verify` | Open | `proof`, `request` (`{ method, params }`), `expectedAudience`; optional `chain`, `card`, `catalog`, `action`, `resource`, `resourceOwner`, `trustedRootIssuers`, `tokenCnfJkt`, `maxChainLength`, `liveStatus`. | `200` with the verifier's result. |

| Field | Meaning |
| --- | --- |
| `proof` | The request proof the agent signed. |
| `request` | The JSON-RPC request the proof was signed for. |
| `expectedAudience` | The caller's own DID: the service the proof was made for. |
| `chain` | The service visas the request carried, root to leaf, when there is one. |
| `catalog` | The scopes the service offers. The effective scopes are intersected with it. |
| `maxChainLength` | Can only lower the server's limit (10 service visas), never raise it. |
| `liveStatus` | `true` reads status lists fresh. A verdict from cached lists is at most `L2`. |

The answer is `200` whether or not the proof verified: read `ok`, `level`, `effectiveScopes` and `reasons` in the body. A body that is not a verify request returns `400`.

## Credentials

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `GET` | `/v1/vcs` | **admin** | Optional `subjectDid`, `status` (`active`, `revoked`, `expired`), `limit`. | Array of credential summaries. |
| `POST` | `/v1/vcs` | **admin** | Credential parameters. | `201` with a credential signed by the server's issuer. |
| `POST` | `/v1/vcs/register` | **admin** | `{ vc }`: a credential signed outside this server. | `201`, or `200` when already registered. |
| `GET` | `/v1/vcs/:vcId` | Open | VC id path param. | The credential and its status. |
| `GET` | `/v1/vcs/:vcId/status` | Open | VC id path param. | `{ vcId, status }`. |
| `POST` | `/v1/vcs/:vcId/revoke` | **admin** | VC id path param. | `{ vcId, revoked: true, revokedAt }`. `409 VC_ALREADY_REVOKED` on a repeat. |
| `POST` | `/v1/vcs/:vcId/renew` | **admin** | Optional overrides. | `201` with the new credential. Only user credentials renew; base visas and service visas answer `400 VALIDATION_ERROR`. |

Revoking one credential here sets its bit on its issuer's status list and does not cascade. To revoke a service visa with everything below it, use `DELETE /v1/grants/:id` or `POST /v1/revocations`.

## Status lists

Each issuer DID has one W3C Bitstring Status List, signed by that issuer. An issuer that holds its own key signs its own list.

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `GET` | `/v1/status-list/:listId` | Open | Status list id. | The signed list, `Content-Type: application/vc+json`, `Cache-Control: no-cache` and an `ETag`. `503 STATUS_LIST_UNSIGNED` while an issuer that holds its own key has not signed the current bits; a verifier reads that as revoked. |
| `GET` | `/v1/status-list/:listId/unsigned` | Open | Status list id. | The list as it stands, with a fresh validity window, for its issuer to sign. |
| `PUT` | `/v1/status-list/:listId` | The issuer's proof | The list, signed by its issuer. | Accepted only with the stored bits and a proof by the issuer's key. |
| `POST` | `/v1/status-list` | **admin** | Optional `listId`. | `201` with the list. Default: the server issuer's list. |

`POST /v1/status-list/entries` and `/links` are under [Service visas](#service-visas).

## Revocation and signals

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/revocations` | Signed by the revoker (`kya-os-revocation+jwt`), or **admin** with `revoker` | `{ request }` with claim `credentialId`; or `{ credentialId, revoker }`. | `{ credentialId, revoker, revoked }`: the credential and every service visa below it. |
| `GET` | `/v1/events/revocations` | Open | Optional `Last-Event-ID`. | Server-sent events: one signed Security Event Token per revoked credential. |
| `GET`, `POST`, `DELETE` | `/v1/events/revocations/webhooks` | **admin** | `{ url }`. | `{ webhooks }`. Each SET is pushed to these URLs too. |

A credential's direct issuer, any ancestor issuer, and the root's responsible party may revoke it; its subject never can. A signal is a cache hint: it never revokes anything by itself, the status list does.

## Registry

There is one agent registry: the Helix agent registry at `https://api.helixid.dev`. There is no service registry, and nothing is public or private: whether an agent can be reached is up to the network it runs on.

| Method | Path | Auth | Response |
| --- | --- | --- | --- |
| `GET` | `/agent/registry/:did` | Open | `{ agent }`: `{ agentDid, name, status, owner, publishedAt, deployment }`, for an agent of this server that is discoverable. `404 DID_NOT_FOUND` for one that is unknown, not discoverable, revoked or deactivated. |

The Helix registry checks every registration against this route on the agent's own server. Search (`GET /agent/registry?q=`), registration and the registry's MCP tools (`search_agents`, `get_agent` at `POST /mcp`) are served by the Helix registry only.

## User challenges

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/challenges` | Open | `did`, `purpose: "user_verification"`. | `201` with `challengeId`, `nonce`, `expiresAt`. |
| `POST` | `/v1/challenges/:challengeId/verify` | Open | `signature` (Ed25519 signature over the nonce bytes, 128 hex chars). | `{ did, verified: true, vc }`. |

A challenge is valid for five minutes. On success, if the DID has no active credential, the server issues a user credential valid for 90 days and returns it as `vc`.

## Sessions

| Method | Path | Auth | Response |
| --- | --- | --- | --- |
| `GET` | `/v1/sessions/public-key` | Open | `{ publicKeyHex, publicKeyMultibase, alg: "EdDSA", crv: "Ed25519" }`. |

The key is generated when the server starts. No route issues session tokens any more, so nothing is signed with it.

## Audit

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `GET` | `/v1/audit-log` | **admin** | Optional `eventType`, `family`, `since`, `correlationId`, `ledgerId`, `cursor`, `limit` (1–500, default 50). | `{ items, nextCursor }`, newest first. |
| `POST` | `/v1/audit-log/events` | **admin** | A typed producer event. | `201` with `{ recorded: true, eventId, eventDigest, entry }`. Unknown members are refused with `400`. |
| `POST` | `/v1/audit-log/evidence`, `GET /v1/audit-log/evidence/:objectId` | **admin** | `{ ref, ciphertextBase64url }`. | Stored evidence. |
| `POST` | `/v1/audit/submissions` | **admin** | A producer submission. | `201` with `{ entry }`, signed by the recorder. A redelivery gets the original entry back. |
| `POST` | `/v1/audit/check` | **admin** | `{ producer }` (a DID). | `{ ok: true, producer }` when the caller could submit for that producer now; otherwise the same `401` or `403` a submission would get. Nothing is recorded. |
| `GET` | `/v1/audit/ledgers`, `/v1/audit/ledgers/:ledgerId/epochs`, `/…/epochs/:epochId/entries`, `/v1/audit/ledgers/:ledgerId/verify` | **admin** | — | Ledgers, epochs, stored entries, and the verify walk. |
| `POST` | `/v1/audit/ledgers/:ledgerId/epochs`, `/legal-holds`, `/disposals`; `/v1/audit/legal-holds/:holdId/release` | **admin** | — | Epoch transitions and retention administration, each recorded. |

The `/v1/audit-log` and `/v1/audit` routes take the admin key as `x-admin-api-key` or as `Authorization: Bearer <key>`. The gate in `@helixid/mcp-middleware` and `helix_mcp_middleware` sends audit by itself to `/v1/audit/submissions`, with the key in `HELIX_API_KEY`: on a self-hosted server that is the admin key, on the hosted API the service's own API key. At startup it calls `/v1/audit/check`.

## OAuth authorization server for MCP clients

An OAuth 2.1 authorization server for MCP clients that speak the MCP authorization spec, so they can call a provider's MCP
server as verified agents without holding a KYA-OS key. Served by the hosted API and by `@helixid/core`'s reference
server (`oauthAuthorizationServerRoutes`); the open-source `helixid` server does not mount it yet. How it fits together:
[MCP Access](../concepts/mcp-access.md).

The endpoints MCP clients call:

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/.well-known/oauth-authorization-server` | Open | RFC 8414 metadata: endpoints, `code` with PKCE `S256` only, grant types `authorization_code` and `refresh_token`, client authentication `none` or `client_secret_basic`. |
| `GET` | `/oauth/jwks.json` | Open | The access-token signing keys (Ed25519), the current one first, then retired ones still in use. |
| `POST` | `/oauth/register` | Open | RFC 7591 dynamic client registration (JSON). Answers `403` when turned off (`HELIX_OAUTH_DCR_ENABLED=false`). |
| `GET` | `/oauth/authorize` | Browser | The authorization request: `response_type=code`, `client_id`, `redirect_uri`, `code_challenge` (S256), `state`, `scope`, and `resource` (required: the registered MCP server URL). Sends the browser to the resource's `loginUrl` with `?helix_authorization=<id>`. |
| `GET` | `/oauth/authorize/login?assertion=` | Browser | Back from the provider's login: the assertion (`typ: helix-oauth-login+jwt`, signed by the service's DID, audience `<API>/oauth/authorize/login`, at most 120 s) names the authorization and the provider's user. On to the consent page, or straight back to the client when a live grant already covers the request. |
| `GET` | `/oauth/authorize/consented?authorization=` | Browser | Back from the consent page; to the client's `redirect_uri` with a code (and `iss`), or an error. |
| `POST` | `/oauth/token` | Client | Form post. `authorization_code` (with `code_verifier`) or `refresh_token`. Answers an access token (RFC 9068 JWT, `typ: at+jwt`, 600 s by default) and a refresh token that rotates on every use; reusing an old one revokes its family. |
| `POST` | `/oauth/revoke` | Client | RFC 7009 revocation of an access or refresh token. |
| `POST` | `/oauth/introspect` | Service | RFC 7662 introspection. Refused unless the host decides who may call it (on the hosted API: a service, with one of its own API keys as HTTP Basic). |

Clients authenticate by `client_secret_basic` or, for a public client, `client_id` alone. Discovery, registration, token,
revocation and introspection answer any origin (`Access-Control-Allow-Origin: *`, no credentials), so browser-based MCP
clients can call them. The access token's claims: `iss` (the API), `aud` (the MCP server URL), `sub` (a hash of the
service DID and the provider's user id), `act.sub` (the Helix-held agent's DID), `scope`, `client_id`, `helix_grant`
(the grant it rests on), `helix_service`, `sid`.

A service registers its MCP servers and sees the clients connected to them:

| Method | Path | Input | Response |
| --- | --- | --- | --- |
| `GET` | `/v1/oauth/resources?serviceDid=` | — | `{ resources }`: the service's live registrations. |
| `POST` | `/v1/oauth/resources` | `{ serviceDid, resource, loginUrl, scopes, displayName?, logoUrl?, defaultScopes?, registrationPolicy?, allowedClientIds?, grantWindowSeconds? }` | `201` with the registration. `resource` is the MCP server URL and `loginUrl` the provider's login page: both https, or http on a loopback host. `registrationPolicy` is `open` (default) or `allowlist`. `409` when the URL is already registered. |
| `GET`, `PATCH`, `DELETE` | `/v1/oauth/resources/:id` | `PATCH`: the fields to change (not `resource` or `serviceDid`). | The registration; `DELETE` revokes it (`204`). |
| `GET` | `/v1/oauth/resources/:id/bindings` | — | `{ bindings }`: the agents Helix holds for clients and users of this service. |
| `DELETE` | `/v1/oauth/bindings/:id` | — | Revokes one client's agent for one user (`204`). |

On a self-hosted server these need the admin key. On the hosted API they need a signed-in console session of the account
that owns the service (an API key is refused).

## The hosted API

`https://api.helixid.dev` serves the core routes above, except the legacy enrollment and service routes: `POST /v1/enrollment-tokens`, `POST /v1/onboard`, `POST /v1/challenges` and `/v1/challenges/:challengeId/verify`, and the core `POST /v1/services` (services are enrolled under the account instead). It adds its own:

- **Accounts.** Sign-up, sign-in and email verification (`/v1/auth/…`). Nothing works until the account's email is verified.
- **API keys.** `/v1/account/api-keys`: each key belongs to one agent or one service, and is shown once. Keys are managed from a signed-in console session, never with an API key.
- **The account's agents, services and custody default** (`/v1/account/…`). Agents are created only with `POST /v1/agents` under the account.
- **Connections.** `/v1/connections`, `/v1/token` and `/v1/connectors`: HelixID brokers an agent's access to a user's account at another service, such as GitHub. See [below](#connections-and-agent-connectors) and [Connections](../concepts/connections.md).
- **Agent connectors and return URLs** (`/v1/account/agents/:agentDid/…`): which connectors each agent may use, and where the connection pages may send its users back. See [below](#account-routes-agent-connectors-and-return-urls).
- **Operator routes** (`/v1/operator/…`), for accounts with the operator role.
- **The OAuth authorization server** for MCP clients ([above](#oauth-authorization-server-for-mcp-clients)), with per-IP limits on registration, the browser steps and the token endpoints. The agents it creates for clients are Helix-held, controlled by the Helix issuer, and count toward neither the account's agent limit nor its daily credential quota.
- **MCP access summary.** `GET /v1/account/audit/access-summary?interval=day|hour&since=&until=&service=<did>` (signed-in session): the account's MCP servers' calls let through and refused, by how the caller was identified (`kyaos`, `helixOauth`, `oauth`, `legacy`, `unidentified`, `unknown`), per hour or day; totals with `verified`, `keyBased` and `verifiedShare`; `upgradeRefusals` (calls refused because a tool needs a verified agent) and `distinctVerifiedAgents`. Default 30 days; at most 168 hourly or 366 daily buckets. The console's Audit page shows it as the MCP access panel.
- **The Helix agent registry**: search and registration at `/agent/registry` and `POST /mcp`.

Routes that need the self-hosted admin key, such as `POST /v1/status-list` or the revocation webhooks, answer `403` there. `POST /v1/agents/:did/sign` works on the hosted API for an agent whose key Helix holds, with that agent's API key.

### Connections and agent connectors

The agent's routes need no API key: each request is a JWS the agent signs with its DID key. A `POST` carries it in the body as `{ request }`; a `GET` or `DELETE` carries it in the `x-helix-request` header. The SDKs' [`kyaos.connections`](./sdk-js.md#upstream-accounts-kyaosconnections) builds them.

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `GET` | `/v1/connectors` | Open | None. | The connectors this deployment runs, with display names and scopes in words, and no secrets. For GitHub it also lists `extras`, the options an owner adds besides the code level (below); `null` for an OAuth 2.0 connector. |
| `POST` | `/v1/connections` | Signed by the agent (`helix-connection-request+jwt`) | Claims: `connector`, `scopes`, `appUserId` (or its earlier name `userRef`), optional `label`, `returnUrl`. | One of three outcomes, below. |
| `GET` | `/v1/connections/:id` | Signed by the agent (`helix-connection-read+jwt`) | None. | The connection. |
| `GET` | `/v1/connections` | Signed by the agent (`helix-connection-read+jwt`) | Claims: `appUserId`, optional `connector`. | `{ connections }`: the person's live connections held by this agent, newest first. |
| `DELETE` | `/v1/connections/:id` | Signed by the agent (`helix-connection-revocation+jwt`) | None. | `{ connection, upstreamRevoked }`. |
| `DELETE` | `/v1/connections` | Signed by the agent (`helix-connection-revocation+jwt`) | Claims: `connector`, `appUserId`, optional `label`. | `{ connection, connections, upstreamRevoked }`: every active connection there, revoked. `404 connection_not_found` when none. |
| `POST` | `/v1/token` | A signed request as the subject token (`helix-token-exchange+jwt`) | An RFC 8693 token exchange, form-encoded. Claims: `connection`, or `connector` with `appUserId` (and `label`); `scope` (required); optional `resource`, `grant`. | `{ access_token, token_type, expires_in, scope }`. Without `resource`, Helix uses the connection's connector's own. Without `scope` (or with a blank one): `400 invalid_scope`, "Name the scope, e.g. repo:read:owner/repo", before any call to GitHub. Helix never picks a scope. For GitHub, every repository named must ask for the same kind:level pairs, or `400 invalid_scope`, "Ask for one set of permissions per token: …". |

`appUserId` is accepted wherever `userRef` was: connect, list, disconnect and the token exchange. `userRef` stays an alias; both with different values are refused with `400 invalid_request`, and both with the same value are accepted (the SDKs send both, so older servers read the person too). A connection carries both, with the same value.

**What `POST /v1/connections` answers:**

| Outcome | Status | Body |
| --- | --- | --- |
| A new link | `201` | `{ outcome: 'link_created', connection, authorizationUrl, expiresAt }`, plus `missingScopes` and `replaces` when it replaces a connection |
| A link for the same request is still waiting, with at least 2 minutes left (or half its lifetime, if shorter) | `200` | `{ outcome: 'link_reused', connection, authorizationUrl, expiresAt }`, the same URL as before, plus `missingScopes` and `replaces` when it replaces a connection |
| An active connection (same agent, connector, person and label) whose live service visa covers everything asked | `200` | `{ outcome: 'already_connected', connection }`, with no link |

"The same request" means the same connector, person, label, scopes (in any order), return URL and connection replaced. A GitHub write service visa covers read of the same kind in the same repository. A link nobody finishes expires after 10 minutes.

**A link that replaces a connection.** When no active connection covers everything asked, but the person has a live one for the same agent, connector and label, the link answer carries `missingScopes` (the asked scopes it does not cover) and `replaces` (its id). The link asks for that connection's scopes, while the agent's base visa still allows them, together with the asked ones; for GitHub, one per kind and repository, write kept over read. Approved, the new connection becomes active and the replaced one is revoked at once (service visa, live tokens, status `revoked`), audited as "replaced by `<new id>`". Declined or expired, the replaced one stays as it was. A GitHub connection for another GitHub account is not replaced: that gives a plain link. See [Connections](../concepts/connections.md#asking-for-more-than-the-connection-covers).

**`returnUrl`** must equal one of the agent's allowed return URLs (after normal URL normalization), or the request is refused with `400 return_url_not_allowed`. After **Continue** or **Decline** (on Helix's page or at the upstream), Helix sends the user there with `303` to `<returnUrl>?connection=<id>&status=active` (or `status=denied`). The agent should confirm with `GET /v1/connections/:id`. Without a return URL, Helix's own pages show as before. The return URL is checked against the agent's list again when the user is sent there; one removed since gets Helix's own page.

**The consent page** (`/v1/connections/:id/consent`, the `authorizationUrl`) shows each asked repository (or scope) as a ticked checkbox, code write on a repository as **Read and push** or **Read only**, and each other GitHub permission as one line in words. The form posts `items=<n>`, `keep_<i>` for each item left ticked, and `access_<i>=read` for a code write item lowered; lowering it also drops `workflows:write` for that repository. Nothing ticked counts as Decline. A form without `items` keeps everything. The service visa and the connection get exactly what was kept. A link that replaces a connection says "`<Agent>` already has access through an earlier approval. It now also asks for: …" above the list, and marks each item **already shared** or **new**.

**Tied to one browser.** `GET /v1/connections/:id/consent` sets a cookie, `helix_cb_<connection id>` (HttpOnly, SameSite=Lax, Secure on https, path `/v1/connections`). The consent forms (Continue and Decline) and the GitHub App install form carry its value again as a hidden field `b`. `POST /v1/connections/:id/consent` and `POST /v1/connections/:id/install` need the cookie and the matching field, and the GitHub callback (`GET /v1/connections/callback`) needs the cookie, checked before the code is exchanged. Opening the link in another browser moves it there. The cookie is cleared once connected or declined.

| Refusal | Status | What the user sees |
| --- | --- | --- |
| `connection_browser_mismatch` | `403` | A page titled "Open the link in the same browser": open the agent's link again in this browser and continue there. |
| `connection_cross_site` | `403` | A page saying the form must be sent from the Helix page it is on (a form posted from another site). |
| `connection_expired` | `410` | At the callback, when the link has moved on meanwhile (expired, declined or ended). A GitHub token the callback got but did not keep is revoked, and so is the service visa. |

Request logs show `/v1/connections/*` URLs without their query (`?[redacted]`), so no consent token, OAuth code or state is logged.

### Fix links in refusals

When the agent's owner can fix a refusal in the console, it carries a link there: `error.fixUrl` in a JSON error, and `error_uri` from the token endpoint (RFC 6749). The link's base is `HOSTED_CONSOLE_BASE_URL` (see [Enterprise server settings](../self-hosting/enterprise-server-settings.md)); `{did}` is URL-encoded.

| Refusal | Code | Link |
| --- | --- | --- |
| Missing scope (connect, token exchange) | `capability_missing` | `{console}/agents/{did}/connectors?connector={connectorId}` |
| Agent revoked (connect, token exchange) | `agent_inactive` | `{console}/agents/{did}` |
| Connection revoked (token exchange) | `connection_inactive` (status revoked), `grant_revoked` | `{console}/connections?tab=linked-accounts&agent={did}` |
| Email not verified (any route) | `EMAIL_NOT_VERIFIED` | `{console}/account/verify-email` |
| Return URL not allowed (connect) | `return_url_not_allowed` | `{console}/agents/{did}` |
| Hand-revoking a scope a connector manages | `CONNECTOR_MANAGED` | `{console}/agents/{did}/connectors?connector={connectorId}` |
| Helix's GitHub App was not given a permission the token needs (token exchange, `403`) | `upstream_permission_missing` | The installation's settings on GitHub: `https://github.com/settings/installations/{id}` for a user, `https://github.com/organizations/{login}/settings/installations/{id}` for an organization |

`upstream_permission_missing` is the one link that is not to the console: GitHub refused the token because the account owner has not yet accepted a permission the App gained. Its message names the account and the permission, for example "The HelixID GitHub App on acme has not been given Pull requests (write) yet: the account owner accepts the new permission on GitHub". A repository the installation does not cover is `upstream_repository_unavailable`.

```json
{
  "error": {
    "code": "capability_missing",
    "message": "This agent's base visa does not allow repo:write:acme/api: its owner must give it github:repo:write",
    "requestId": "req_5f0c2a9e1b7d4c3a8e6f",
    "fixUrl": "https://app.helixid.dev/agents/did%3Aweb%3Aapi.helixid.dev%3Aagents%3A9f2c/connectors?connector=github-app"
  }
}
```

### Account routes: agent connectors and return URLs

All under `/v1/account/agents/:agentDid`, with a signed-in console session, as every account route: an API key is refused with `403 API_KEY_NOT_ALLOWED`. Another account's agent, or an unknown one, answers `404 DID_NOT_FOUND`.

| Method | Path | Input | Response |
| --- | --- | --- | --- |
| `GET` | `/connectors` | None. | `{ agentDid, connectors }`: every connector the operator turned on, plus any this agent still has that was turned off since (`connector.enabled: false`). |
| `PUT` | `/connectors/:connectorId` | `{ access: 'read' \| 'write', extras?: [...] }` for GitHub, or `{ scopes: [...] }` from the connector's list for an OAuth 2.0 connector. | `201` when added, else `200`: `{ change: 'added' \| 'changed' \| 'unchanged', connector, issued, adopted, revoked, tokensRevoked, writeTokensRevoked }`. `issued`, `adopted` and `revoked` are base visa ids; `tokensRevoked` is how many live tokens were revoked because they carry a permission the change took away (`writeTokensRevoked` is its earlier name, the same number). `400 VALIDATION_ERROR`, `404 CONNECTOR_NOT_FOUND` (not turned on), `409 AGENT_REVOKED`. |
| `DELETE` | `/connectors/:connectorId` | None. | `{ agentDid, connector, revokedBaseVisas, endedConnections, failedConnections }`. The connector's base visas are revoked and the agent's connections there end at once. If one could not be ended, it is in `failedConnections` and the connector stays listed (`incomplete`, no base visas); removing it again ends the rest. `404 CONNECTOR_NOT_ADDED`. |
| `GET` | `/return-urls` | None. | `{ agentDid, returnUrls }`. |
| `PUT` | `/return-urls` | `{ returnUrls: [...] }`, the whole list. | `{ agentDid, returnUrls }`. |

Each connector in `GET /connectors` is:

| Field | Meaning |
| --- | --- |
| `connector` | `{ id, kind, displayName, enabled, levels, extras, scopes }`. `kind` is `github-app` or `oauth2`; `levels` is `['read', 'write']` for GitHub; `extras` is GitHub's other options (below), `null` for OAuth 2.0; `scopes` lists an OAuth 2.0 connector's scopes with labels. |
| `status` | `added`; `incomplete` (added, but a base visa it needs was revoked some other way); `available_manual` (the agent holds a matching scope typed by hand); or `not_added`. |
| `missingCapabilities` | For `incomplete`: the base visas to issue again. `PUT` the same choice to repair it. |
| `access`, `extras`, `scopes` | The level and ticked extras (GitHub) or ticked scopes (OAuth 2.0), when added. `extras` is `[]` otherwise. |
| `baseVisas` | `[{ vcId, capability, status, addedBy }]`, `addedBy` being for example `GitHub connector`. |
| `manual` | `{ capabilities, access, scopes, extras }`: matching scopes typed by hand, not managed by the connector. |
| `pendingActivation` | `true` for a connector added to an agent that is not active yet: `status` is `added`, and `baseVisas` and `missingCapabilities` are empty until the agent becomes active. |
| `addedAt`, `updatedAt` | When added and last changed. |

**GitHub extras.** The values of `extras` are `pulls:write`, `issues:read`, `issues:write`, `checks:read` and `workflows:write`. Left out or `[]` means none. At most one `issues:*`; `workflows:write` only with `access: 'write'` (else `400`, "Workflow files need Write", so lowering to read with Workflow files ticked is refused: send `extras` without it); any other value is `400`. `connector.extras` lists them as the console shows them:

```json
[
  { "id": "pulls:write", "label": "Pull requests", "hint": "Open and update pull requests." },
  { "id": "issues", "label": "Issues", "levels": ["read", "write"], "hint": "Read issues, or open, edit and comment on them." },
  { "id": "checks:read", "label": "CI results", "hint": "See checks and commit statuses." },
  { "id": "workflows:write", "label": "Workflow files", "hint": "Change .github/workflows files. Needs Write.", "requiresWrite": true }
]
```

`issues` with `levels` is sent as `issues:read` or `issues:write`.

What adding issues: GitHub **read** gives the base visa `github:repo:read`; **write** gives `github:repo:read` and `github:repo:write`. Each extra gives `github:<kind>:<level>`, a write one its read too: `pulls:write` gives `github:pulls:read` and `github:pulls:write`; `issues:read` gives `github:issues:read`; `issues:write` gives `github:issues:read` and `github:issues:write`; `checks:read` gives `github:checks:read`; `workflows:write` gives `github:workflows:write`. An OAuth 2.0 connector gives `<connectorId>:<scope>` for each ticked scope. Adding over a matching scope typed by hand takes that base visa over instead of issuing a second one (it is listed in `adopted`). Lowering write to read, or removing an extra, revokes the base visas no longer wanted and the agent's live tokens at that connector that carry a permission its base visas no longer allow; the connections stay, and the other tokens keep working. If a hand-typed base visa still allows it (`github:repo:write`, say), those tokens are left alone. Raising back, or adding the extra again, needs no new approval from the user. `incomplete` and `missingCapabilities` cover extras too. A scope typed by hand stays as it is when a connector is added at a lower level. Each change is audited as `configuration.changed`.

- **One change at a time** per agent and connector, also across API instances. A change that waits more than 15 seconds for another is refused with `409 CONNECTOR_CHANGE_IN_PROGRESS`.
- **A base visa Helix could not issue** is refused with `409 BASE_VISA_NOT_ISSUED`.
- **An agent not active yet.** An agent the account created that holds its own key, and is still waiting for `helix init` or its own hosting, takes connectors too: they are saved with `pendingActivation: true` and nothing is issued. When the agent becomes active, Helix issues their base visas and marks them as the connector's. A failure there never blocks the activation: the connector shows `incomplete`, and `PUT` with the same choice repairs it. An own-hosted agent's card is made at enrollment, so the published card shows these base visas only once the owner publishes it again.

Return URLs: at most 20. Each is an absolute `https` URL, or `http` on `localhost`, `127.0.0.1` or `[::1]`; no user name or password, no `#fragment`, at most 2048 characters. They are stored normalized and without duplicates. Anything else is refused with `400 VALIDATION_ERROR`.

Existing routes gain:

- `GET /v1/account/agents/:agentDid/visas`: each base visa has `addedBy: { connector, displayName }`, or `null` when it was typed by hand.
- `GET /v1/account/connections` (the console's **Linked accounts**) and the connection in the `DELETE /v1/account/connections/:id` answer: `connectorDisplayName` (such as `GitHub`) and `appUserId`.
- `DELETE /v1/agents/:did/attestations/:capability`: refuses a scope a connector manages with `409 CONNECTOR_MANAGED` and a fix link to the connector. Scopes typed by hand are revoked as before.

## Removed routes

| Removed | Use instead |
| --- | --- |
| `POST /v1/agents/:did/vp`, `POST /v1/vp/verify` | There are no Verifiable Presentations. The agent signs a request proof; the service verifies it, or calls `POST /v1/verify`. |
| `POST /v1/grants` | A chain starts at user consent (`POST /v1/consent/requests`) or with a hand-off the agent signs itself (`POST /v1/status-list/entries`, then `/links`). |
| `POST /v1/consent/renewals` | Nothing. A service visa is never renewed; the agent asks for consent again when it ends. |
| `POST /v1/agents/:did/delegate` | A hand-off, or `POST /v1/grants/:id/hops`. |
| `POST /v1/service-delegation-grants`, `GET /v1/service-delegation-grants/agent-scopes` | The consent link a `needs_authorization` answer carries. |
| `/v1/vcs/grant/prepare`, `/v1/vcs/grant/finalize` | Nothing. |
| `POST /v1/audit-log/vp-verification`, `/consent-granted` | Nothing. The gate sends audit by itself. |

## Errors

Every error response has the same shape:

```json
{
  "error": {
    "code": "VC_NOT_FOUND",
    "message": "Credential not found",
    "requestId": "req_5f0c2a9e1b7d4c3a8e6f"
  }
}
```

Some errors add a `details` object. On the hosted API, a refusal the agent's owner can fix in the console also carries `fixUrl` (see [Fix links in refusals](#fix-links-in-refusals)). A request body that fails schema validation returns `400 VALIDATION_ERROR`. The status of a few codes depends on where they are raised; the table gives the usual one.

The codes you are most likely to meet:

| Code | HTTP | Meaning |
| --- | --- | --- |
| `VALIDATION_ERROR` | 400 | The request is malformed or missing a required field. |
| `ADMIN_AUTH_REQUIRED` | 403 | `x-admin-api-key` is missing or wrong (self-hosted). |
| `ACCOUNT_AUTH_REQUIRED` | 403 | No valid API key or session (hosted). |
| `EMAIL_NOT_VERIFIED` | 403 | The account's email is not verified yet (hosted). |
| `CUSTODY_HELIX_UNAVAILABLE` | 400 | The open-source server holds no agent keys: `keyCustody: "helix"` or `/sign` was asked for. |
| `INTERNAL_ERROR` | 500 | Unexpected failure. Details are logged, not returned. `503` when Helix DID hosting is asked for and `DID_DOMAIN` is not set. |
| `DID_NOT_FOUND` | 404 | No such DID on this server, or an agent the registry does not list. On the hosted account agent routes: not one of this account's agents. |
| `DID_DEACTIVATED` | 410 | The DID was deactivated, for example because the agent was revoked. |
| `DID_DOCUMENT_UNRESOLVED` | 422 | An own-hosted `did.json` or `card.json` does not resolve to what was registered. |
| `VC_NOT_FOUND` | 404 | No such credential, or no such service visa. |
| `VC_ALREADY_REVOKED` | 409 | Revoking a credential that is already revoked. |
| `VC_INVALID_PRIVILEGE_SCOPE` | 400 | A requested scope is not a valid scope. |
| `INVALID_EXPIRY` | 400 | An enrollment token `expiry` that is not a positive whole number of days. |
| `ENROLLMENT_TOKEN_NOT_FOUND` | 404 | Unknown enrollment token. |
| `ENROLLMENT_TOKEN_EXPIRED` | 400, 410 | The token is past its expiry (`410` from `helix init`). |
| `ENROLLMENT_TOKEN_ALREADY_USED` | 409 | The token was already redeemed. |
| `ENROLLMENT_PROOF_INVALID` | 400 | The signature `helix init` sent does not verify. |
| `CUSTODY_SUBJECT_NOT_FOUND` | 404 | No agent, service or owner with that DID was created here. |
| `CUSTODY_STATE_INVALID` | 409 | The subject is not in a state that allows this, for example not yet active. |
| `AGENT_REVOKED` | 403 | The agent was revoked. `409` when adding or changing a connector on it (hosted). |
| `KEY_RECOVERY_UNAVAILABLE` | 501 | Lost-key recovery is not available. |
| `MAX_DELEGATION_DEPTH_EXCEEDED` | 400 | A new service visa would pass the agent's delegation depth limit. |
| `DELEGATION_CHAIN_INVALID` | 400 | A service visa copy or new service visa breaks a chain rule (`409` for a duplicate, `403` for the wrong signer). |
| `DELEGATION_PARENT_VC_NOT_FOUND` | 404 | No stored service visa with that id. |
| `SERVICE_ALREADY_EXISTS` | 409 | A service with that name is already enrolled. |
| `STATUS_LIST_UNSIGNED` | 503 | The issuer has not signed its list's current bits. |
| `REVOCATION_REQUEST_INVALID` | 400 | The revocation request is malformed. |
| `REVOCATION_SIGNATURE_INVALID` | 401 | The revocation request's signature does not verify. |
| `REVOCATION_FORBIDDEN` | 403 | The signer may not revoke that credential, or may not claim a status-list entry here. |
| `CONSENT_REQUEST_INVALID` | 400 | A signed request is malformed, its `aud` or `iat` is wrong, or its `jti` was used. `403` when the signer is not the party the request is for. |
| `CONSENT_REQUEST_SIGNATURE_INVALID` | 401 | A signed request's signature does not verify against the signer's DID. |
| `CONSENT_SERVICE_UNKNOWN` | 403 | The service is not enrolled on this server, or was revoked. |
| `CONSENT_GRANT_SCOPE_NOT_ALLOWED` | 403 | The consent request asks for a scope the agent has no base visa for. |
| `CONSENT_REQUEST_NOT_FOUND` | 404 | No such consent request. |
| `CONSENT_REQUEST_CLOSED` | 410 | The consent request already ended: approved, denied or expired. |
| `CONSENT_PASS_INVALID` | 403 | The consent pass is missing, expired, used, or not signed by the request's service. |
| `CONSENT_PAGE_SESSION_INVALID` | 403 | An approve or deny that did not come from the page's own session. |
| `CONSENT_DURATION_INVALID` | 400 | No duration, or one the page did not offer. |
| `CONSENT_SCOPES_INVALID` | 400 | No scope left ticked, or one that was not requested. |
| `CONSENT_GRANT_ALTERED` | 409 | The service visa changed between showing the page and approving it. |
| `CONSENT_NOT_FOUND` | 404 | No such consent to withdraw. |
| `CONSENT_WITHDRAWN` | 409 | The consent was already withdrawn. |
| `CHALLENGE_NOT_FOUND` | 404 | Unknown challenge. |
| `CHALLENGE_EXPIRED` | 410 | The challenge is past its expiry. |
| `CHALLENGE_ALREADY_VERIFIED` | 409 | The challenge was already used. |
| `CHALLENGE_SIGNATURE_INVALID` | 400 | The signature over the nonce does not verify. |
| `AUDIT_EVENT_INVALID` | 400 | An audit event does not match the event contract. |
| `API_KEY_NOT_ALLOWED` | 403 | An API key on a route that needs a signed-in console session (hosted). |
| `CONNECTOR_NOT_FOUND` | 404 | No connector with that id is turned on (hosted). |
| `CONNECTOR_NOT_ADDED` | 404 | The connector is not added to this agent (hosted). |
| `CONNECTOR_MANAGED` | 409 | A scope a connector manages was revoked by hand: change the connector's level or remove it instead (hosted). |
| `CONNECTOR_CHANGE_IN_PROGRESS` | 409 | Another change to this connector on this agent is still running: try again in a moment (hosted). |
| `BASE_VISA_NOT_ISSUED` | 409 | Helix could not issue a base visa the connector needs (hosted). |

The connection routes and the token endpoint use their own lower-case codes (hosted):

| Code | HTTP | Meaning |
| --- | --- | --- |
| `invalid_request` | 400 | A malformed request, or `appUserId` and `userRef` with different values. |
| `invalid_scope` | 400 | A token request that names no scope, a scope the connector does not have, or not an `owner/repo` name. |
| `return_url_not_allowed` | 400 | `returnUrl` is not one of the agent's allowed return URLs. |
| `capability_missing` | 403 | The agent's base visas do not allow a scope asked for. |
| `agent_inactive` | 403 | The agent was revoked. |
| `connector_unknown` | 400 | No such connector is turned on. |
| `connection_not_found` | 404 | No such connection, or nothing active to disconnect. |
| `connection_inactive`, `grant_revoked` | 403 | The connection is not active, or its service visa was revoked. |
| `connection_browser_mismatch` | 403 | A consent, install or callback step from another browser than the one the link was opened in. |
| `connection_cross_site` | 403 | A consent or install form posted from another site. |
| `connection_expired` | 410 | The link expired, or, at the GitHub callback, the connection moved on meanwhile. |

The full list is in [`src/core/errors/codes.ts`](https://github.com/helixid/helix-core/blob/main/src/core/errors/codes.ts). It also defines codes that no route returns any more, such as the `VP_*` codes, and codes used only by the hosted service or the SDKs.
