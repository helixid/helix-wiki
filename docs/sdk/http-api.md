---
id: http-api
title: HTTP API
sidebar_label: HTTP API
sidebar_position: 8
description: The helix-api HTTP routes — agents and key custody, services, grants, verification, credentials, status lists, DIDs, challenges, and audit.
---

# HTTP API

Routes served by `helix-api`, as implemented by the route plugins in [`@helixid/core`](./core.md) **4.1.0**.

The hosted API is at `https://api.helixid.dev`. For a self-hosted server the base URL is whatever you set as `API_BASE_URL`; a local server usually runs at `http://localhost:3000`.

## Authentication

**Hosted API.** Send an API key as `Authorization: Bearer <key>`. An API key is tied to one agent or one service. An agent's key can only sign for that agent. A service's key can only write audit for that service. There are no account-wide keys.

**Self-hosted server.** There is one credential: the operator's admin key, sent as the `x-admin-api-key` header. It must equal `HELIX_ADMIN_API_KEY`. A missing or wrong key returns `403 ADMIN_AUTH_REQUIRED`. The admin key is all-or-nothing: anyone holding it can create agents, issue grants, revoke credentials, and ask the server to sign for any agent whose key it holds.

Routes that check no key: `GET /health`, the DID document and Entity Card routes, `GET /v1/dids/:did`, `GET /v1/vcs/:vcId`, `GET /v1/vcs/:vcId/status`, `GET /v1/status-list/:listId`, `POST /v1/verify`, `GET /v1/sessions/public-key`, `POST /v1/enrollment-tokens`, `POST /v1/onboard`, `POST /v1/challenges`, and `POST /v1/challenges/:challengeId/verify`.

:::caution[Before exposing a self-hosted API]
`POST /v1/enrollment-tokens` does not check the admin key in the core route plugin, even though minting a token decides an agent's scopes. Treat it as an operator action and restrict who can reach it at the network layer.
:::

## Health and discovery

| Method | Path | Auth | Response |
| --- | --- | --- | --- |
| `GET` | `/health` | Open | `status`, `version`, `environment`, `storageAdapter`, `database`, `cacheAdapter`, `didMethod`, `issuerDid`. |
| `GET` | `/.well-known/did.json` | Open | The server's issuer DID document. |
| `GET` | `/<kind>/<id>/did.json` | Open | The DID document for `did:web:<DID_DOMAIN>:<kind>:<id>`. `<kind>` is `accounts`, `agents` or `services`. |
| `GET` | `/<kind>/<id>/card.json` | Open | The Entity Card for that DID. An agent's card carries its `AgentIdentityCredential` and its `CapabilityAttestationCredential`s. |

These routes are how `did:web` DIDs hosted by this server resolve. A verifier reads them directly; it needs no key.

## DIDs

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/dids` | `authorize` (action `create`) | `publicKeyHex` (64 hex chars), `subjectType` (`agent` or `user`), optional `domains` (up to 10 `https://` URLs). | `201` with `id`, `subjectType`, `controller`, `publicKey`, `hederaTransactionId`, `didDocument`. |
| `GET` | `/v1/dids/:did` | Open | DID path param, optional `?live=true`. | The DID document. `410 DID_DEACTIVATED` if deactivated. |
| `POST` | `/v1/dids/:did/services` | `authorize` (action `update`) | `id`, `type`, `serviceEndpoint` (`https://` URL). | Updated DID document. |
| `DELETE` | `/v1/dids/:did/services/:endpointId` | `authorize` (action `update`) | DID and endpoint id path params. | Updated DID document. |
| `POST` | `/v1/dids/:did/deactivate` | `authorize` (action `deactivate`) | DID path param. | `{ did, deactivated: true }`. Permanent. |

The `:did` param accepts `did:key`, `did:web`, and `did:hedera` identifiers. Which method `POST /v1/dids` mints is set by `DID_METHOD`.

## Agents and key custody

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/agents` | **admin** | `name`, optional `scopes`, `requestedDomains`, `maxDelegationDepth` (0–5, default `0`), and the custody choice: `keyCustody`, `didHosting`. | `201` with the new agent. For an agent that holds its own key, also the enrollment token `helix init` takes. |
| `POST` | `/v1/agents/:did/sign` | **admin**, or the agent's API key | `payload` (the bytes to sign, base64url), `kid`. | `{ did, kid, alg: "EdDSA", signature }`. |
| `GET` | `/v1/agents/:did/custody` | **admin** | None. | How the agent's key is held, and its status. |
| `GET` | `/v1/agents/:did/credentials` | **admin** | None. | The agent's identity credential and attestations. |

**Key custody.** Each agent's key is held in one of two ways:

- **Helix-held key** (`keyCustody: "helix"`). The server generates the key and keeps it. The agent signs by calling `POST /v1/agents/:did/sign`; in the SDKs this is `HelixCustodialSigner`. This is the default for a new account on the hosted service.
- **Own key** (`keyCustody: "self"`). The server returns an enrollment token. `helix init` generates the key on the agent's host and registers only the public key. A request that carries private key material is refused.

`didHosting` is `"helix"` (the server serves the DID document and card) or `"own"` (you publish them on your own domain, then run `helix activate`).

**Signing.** `POST /v1/agents/:did/sign` signs the given bytes with the key the server holds for that agent. The server refuses to sign for a revoked agent (`403 AGENT_REVOKED`). An agent's API key can only sign for that agent.

**Enrollment tokens.** `POST /v1/enrollment-tokens` and `POST /v1/onboard` remain: a token is minted with `agentName`, `requestedScopes` and optional `requestedDomains` and `expiry`, and redeemed once.

## Services

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/services` | **admin** | `name`, `domain`, `requiredScopes`, optional `description`, `framework`, and the custody choice. | `201` with the service and its DID. |

A service has a DID of the kind `services`. Agents name it as the `audience` of every request proof, and every grant for the service names it as its target.

## Grants

A grant is a chain of signed hops. See [Delegation & Grants](../concepts/delegation.md).

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/grants` | **admin** | `issuer`, `invoker`, `invocationTarget`, `allowedAction` (array of scopes), optional `caveats`, `validUntil`. | `201` with `{ hop }`: the root hop. |
| `POST` | `/v1/grants/:id/hops` | **admin** | `invoker`, `allowedAction`, optional `caveats`, `validUntil`. | `201` with the new hop, issued under hop `:id`. |
| `GET` | `/v1/grants/:id/chain` | **admin** | Hop id. | `{ chain }`: the stored chain, root to leaf, that ends at `:id`. |
| `DELETE` | `/v1/grants/:id` | **admin** | Hop id. | `{ revokedVcIds }`. Revokes the hop and every hop below it. |

A further hop is refused when it would allow more than its parent. A verifier computes the effective scopes as the agent's verified attestations ∩ the leaf hop's allowed action ∩ the service's catalog.

## Verification

A service normally verifies in its own process, with the gate in [`@helixid/mcp-middleware`](./mcp.md). This route runs the same verifier for callers that want HelixID to do it.

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/verify` | Open | `proof`, `request` (`{ method, params }`), `expectedAudience`; optional `chain`, `card`, `catalog`, `action`, `liveStatus`. | `200` with the verifier's result. |

| Field | Meaning |
| --- | --- |
| `proof` | The request proof the agent signed. |
| `request` | The JSON-RPC request the proof was signed for. |
| `expectedAudience` | The caller's own DID: the service the proof was made for. |
| `chain` | The grant the request carried, root to leaf, when there is one. |
| `catalog` | The scopes the service offers. The effective scopes are intersected with it. |

The answer is `200` whether or not the proof verified: read `ok`, `effectiveScopes` and `reasons` in the body. A body that is not a verify request returns `400`.

## Credentials

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `GET` | `/v1/vcs` | **admin** | Optional `subjectDid`, `status` (`active`, `revoked`, `expired`), `limit`. | Array of credential summaries. |
| `POST` | `/v1/vcs/register` | **admin** | `{ vc }` — a credential signed outside this server. | `201`, or `200` when already registered: `{ vcId, alreadyRegistered }`. |
| `GET` | `/v1/vcs/:vcId` | Open | VC id path param. | The credential and its status. |
| `GET` | `/v1/vcs/:vcId/status` | Open | VC id path param. | `{ vcId, status }`. |
| `POST` | `/v1/vcs/:vcId/revoke` | **admin** | VC id path param. | `{ vcId, revoked: true, revokedAt }`. `409 VC_ALREADY_REVOKED` on a repeat. |
| `POST` | `/v1/vcs/:vcId/renew` | **admin** | Optional overrides. | `201` with the new credential. |

Revoking an agent's identity credential sets its bit on the status list. The next call from that agent is refused by every verifier that reads the list.

## Status lists

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `GET` | `/v1/status-list/:listId` | Open | Status list id. | The signed status list credential. |
| `POST` | `/v1/status-list` | **admin** | Optional `listId`, `length`. | `201` with the status list credential. |

An agent's identity credential is issued by its account's DID, and its revocation entry sits on the account's status list. That list is signed with the account's key and hosted here.

## User challenges

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/challenges` | Open | `did`, `purpose: "user_verification"`. | `201` with `challengeId`, `nonce`, `expiresAt`. |
| `POST` | `/v1/challenges/:challengeId/verify` | Open | `signature` (Ed25519 signature over the nonce bytes, 128 hex chars). | `{ did, verified: true, vc }`. |

A challenge is valid for five minutes. On success, if the DID has no active credential, the server issues a user credential valid for 90 days and returns it as `vc`.

## Audit log

| Method | Path | Auth | Input | Response |
| --- | --- | --- | --- | --- |
| `GET` | `/v1/audit-log` | **admin** | Optional filters. | Audit events, one page at a time. |

Services do not post audit events themselves. The gate in `@helixid/mcp-middleware` and `helix_mcp_middleware` sends audit by itself, using the service's API key (`HELIX_API_KEY`).

## Removed routes

| Removed | Use instead |
| --- | --- |
| `POST /v1/agents/:did/vp`, `POST /v1/vp/verify` | There are no Verifiable Presentations. The agent signs a request proof; `POST /v1/verify` runs the verifier. |
| `POST /v1/agents/:did/delegate` | `POST /v1/grants/:id/hops`. |
| `POST /v1/service-delegation-grants`, `GET /v1/service-delegation-grants/agent-scopes` | `POST /v1/grants`, or the consent link a `needs_authorization` answer carries. |
| `POST /v1/audit-log/events`, `/vp-verification`, `/consent-granted` | Nothing. The gate sends audit by itself. |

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

Some errors add a `details` object. A request body that fails schema validation returns `400 VALIDATION_ERROR`.

The codes you are most likely to meet:

| Code | HTTP | Meaning |
| --- | --- | --- |
| `VALIDATION_ERROR` | 400 | The request is malformed or missing a required field. |
| `ADMIN_AUTH_REQUIRED` | 403 | `x-admin-api-key` is missing or wrong, or the route has no key configured. |
| `INTERNAL_ERROR` | 500 | Unexpected failure. Details are logged, not returned. |
| `DID_NOT_FOUND` | 404 | No such DID on this instance. |
| `DID_ALREADY_EXISTS` | 409 | A DID already exists for this public key. |
| `DID_DEACTIVATED` | 410 | The DID was deactivated. |
| `DID_METHOD_NOT_AVAILABLE` | 501 | The requested DID method is not available on this instance. |
| `UNSUPPORTED_DID_METHOD` | 400 | The DID uses a method the API does not handle. |
| `SERVICE_ENDPOINT_NOT_FOUND` / `SERVICE_ENDPOINT_ALREADY_EXISTS` | 404 / 409 | DID document service-endpoint edits. |
| `HEDERA_ANCHOR_FAILED` / `HEDERA_RESOLUTION_FAILED` | 502 | A Hedera write or mirror-node read failed. |
| `VC_NOT_FOUND` | 404 | No such credential, or no such hop. |
| `VC_ALREADY_REVOKED` | 409 | Revoking or renewing a credential that is already revoked. |
| `AGENT_REVOKED` | 403 | The server was asked to sign for a revoked agent. |
| `STATUS_LIST_INDEX_EXHAUSTED` | 503 | The status list has no free entries. |
| `SERVICE_ALREADY_EXISTS` / `SERVICE_REVOKED` | 409 | Duplicate service name, or the service was revoked. |
| `ENROLLMENT_TOKEN_NOT_FOUND` | 404 | Unknown enrollment token. |
| `ENROLLMENT_TOKEN_EXPIRED` | 400 | The token is past its expiry. |
| `ENROLLMENT_TOKEN_ALREADY_USED` | 409 | The token was already consumed. |
| `CHALLENGE_NOT_FOUND` | 404 | Unknown challenge. |
| `CHALLENGE_EXPIRED` | 410 | The challenge is past its expiry. |
| `CHALLENGE_ALREADY_VERIFIED` | 409 | The challenge was already used. |
| `CHALLENGE_SIGNATURE_INVALID` | 400 | The signature over the nonce does not verify. |

The full list is in [`src/core/errors/codes.ts`](https://github.com/helixid/helix-core/blob/main/src/core/errors/codes.ts). It also defines codes that the self-hosted routes never return.
