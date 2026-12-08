---
id: verifiable-credentials
title: Agent Credentials
sidebar_label: Agent Credentials
sidebar_position: 3
description: The capability attestations an agent holds, who signs them, where they are published, and how a service checks them on each call.
---

# Agent Credentials

A **Verifiable Credential (VC)** is a signed statement by an issuer about a subject. HelixID follows the [W3C VC Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/).

An agent's credentials are long-lived. What the agent signs fresh for every call is a short **request proof**: a signature over that one request, made with the agent's key.

An agent has no identity credential. It is its [DID](./dids-and-identity.md), its capability attestations and the [grants](./delegation.md) given to it.

## Credential types

| Type | How many | Signed by | Says |
| --- | --- | --- | --- |
| `CapabilityAttestationCredential` | One per scope | The account that controls the agent's DID | That the agent may use that one scope, and how far it may hand work on (`maxDelegationDepth`) |
| `DelegationCredential` | One per link of a grant | The party that gives the authority: a user at consent, or an agent | What the agent may do at one service, and for whom |

The attestations are published on the agent's **Entity Card** (`card.json`), which is reachable from the agent's DID document. A service does not receive them from the agent: it reads the card.

A [grant](./delegation.md) is a chain of `DelegationCredential` links. The agent carries it with the request.

## Who signs the attestations

The attestations are signed by the agent's **controller**: the account DID named as `controller` in the agent's DID document. On the hosted service that is the account's own DID; HelixID's issuer key signs none of them. On the open-source server, which has no accounts, the controller is the server's issuer DID: `HELIX_ISSUER_DID`, with its key in `HELIX_SIGNING_KEY`.

Each attestation's revocation entry sits on its issuer's status list. HelixID hosts that list; it is signed with the issuer's key. An owner that holds its own key can also sign an attestation itself and hand HelixID the copy.

Each attestation carries:

- `credentialSubject.capability` — the one scope.
- `credentialSubject.maxDelegationDepth` — a whole number from `0` to `5`. It is set when the agent is created, defaults to `0`, and HelixID writes the same value on every attestation of the agent. See [Depth limits](./delegation.md#depth-limits).
- `validUntil` — two years after issue unless another end is given.

A service chooses which attestation issuers it accepts with the verifier's `trustedIssuers` setting. The default, `'*'`, accepts any issuer whose signature verifies.

In the hosted console an attestation is shown as a **base visa**, a grant as a **service visa**, and the agent's DID as its **passport**.

## Scopes

Scopes are plain strings. HelixID does not impose a vocabulary or a format: `read:orders`, `flights.book` and `orders:admin` are all valid. A scope may not contain whitespace or commas, is at most 255 characters, and is compared exactly — there are no wildcards and no hierarchy.

The service owns its own catalog, since only it knows what its tools do.

Three scope sets matter when a call is verified:

- **The agent's attestations** — the scopes its `CapabilityAttestationCredential`s cover.
- **The grant's allowed action** — what the last link of the grant allows, when the agent acts under a grant.
- **The service's catalog** — the scopes the service puts on its tools.

The **effective scopes** are what all three allow. See [Authorization & Scopes](./authorization-and-scopes.md).

## How an agent calls a service

The agent signs a per-request proof and puts it in the MCP request's `_meta`. The call itself is a normal MCP JSON-RPC `tools/call`, POSTed to the service's `/mcp`.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { kyaos } from '@helixid/sdk-js'

const request = await kyaos.withRequestProof(
  { name: 'lookup_order', arguments: { orderId: 'ORD-1001' } },
  signer,
  {
    audience: serviceDid, // the service's DID
    chain,                // optional: the grant the agent acts under
  },
)
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_sdk import kyaos

request = kyaos.with_request_proof(
    {"name": "lookup_order", "arguments": {"orderId": "ORD-1001"}},
    signer,
    audience=service_did,  # the service's DID
    chain=chain,           # optional: the grant the agent acts under
)
```

</TabItem>
</Tabs>

A proof is bound to one request body and one service: `audience` must be the service's **DID**. It carries a nonce and lives 60 seconds at most. A proof captured at service A is refused by service B, and the same proof is refused a second time.

The proof goes in `params._meta["org.kya-os/request-proof"]`, and the chain, when there is one, in `params._meta["org.kya-os/delegation-chain"]`.

The `signer` holds the agent's key or reaches it. With a Helix-held key (hosted service only) it is a `HelixCustodialSigner`; with the agent's own key it is an `EnvSigner`. See [Choosing key custody](../get-started/installation-and-modes.md#choosing-key-custody).

## What verification checks

The service verifies in its own process, with the gate from [`@helixid/mcp-middleware`](../integrations/mcp.md) or `helix_mcp_middleware`. The verifier resolves the agent's DID document and card, then checks:

1. **The request proof** — the signature against the agent's DID public key, the audience, the request body, the nonce and the 60-second window
2. **The attestations** on the agent's card — each one's signature, issuer, subject and validity
3. **The grant**, when one is carried — every link's signature, that no link allows more than its parent, who started the chain, and the depth limits
4. **Revocation status** of the attestations and of every link

The HelixID API is not asked whether to allow the call. `POST /v1/verify` exists on the API for callers that want HelixID to run the same verifier.

## Managing an agent's attestations

| Step | API |
| --- | --- |
| Read HelixID's copy of everything issued to an agent: its attestations and the links given to it | `GET /v1/agents/:did/credentials` |
| Add an attestation for one scope (signed by the controller), or hand HelixID one the owner signed | `POST /v1/agents/:did/attestations` with `{capability, validUntil?}` or `{attestation}` |
| Revoke the active attestations for one scope | `DELETE /v1/agents/:did/attestations/:capability` |
| Revoke the whole agent | `POST /v1/agents/:did/revoke` — see [Revocation](./revocation.md#revoking-an-agent) |

On a self-hosted server these need the `x-admin-api-key` header. On the hosted service an account manages its own agents' attestations, and the console shows them as base visas.

## Credential lifecycle

The `/v1/vcs` routes work on any credential HelixID keeps:

| Step | API | SDK |
| --- | --- | --- |
| Fetch | `GET /v1/vcs/:vcId` | `HelixClient.getVC()` |
| List | `GET /v1/vcs` | `HelixClient.listVCs()` |
| Check status | `GET /v1/vcs/:vcId/status` | `HelixClient.checkVCStatus()` → `active` / `revoked` / `expired` |
| Revoke one credential | `POST /v1/vcs/:vcId/revoke` | `HelixClient.revokeVC()` |
| Renew a user credential | `POST /v1/vcs/:vcId/renew` | `HelixClient.renewVC()` |

Fetching one credential and checking its status need no key. Listing, revoking and renewing need the `x-admin-api-key` header on a self-hosted server.

Renewal issues a **new** credential from an existing one, and only for a user credential (`HelixUserCredential`). An attestation, a delegation link or a consent grant is refused with `400 VALIDATION_ERROR`: those are issued again by whoever signs them. A consent grant is never renewed; when it ends, the user is asked again.

## JSON-LD context

<span className="helix-badge helix-badge--planned">Planned</span>

Capability attestations reference two contexts: `https://www.w3.org/ns/credentials/v2` (hosted by W3C) and a HelixID-specific context, `https://helixid.io/contexts/v1`, that is **not yet hosted**.

Today credentials are signed with `eddsa-jcs-2022` over canonical JSON, and verification does not fetch the custom context, so local and self-hosted flows work. Hosting it is required before HelixID can claim full public JSON-LD/VC ecosystem interoperability. See the [Roadmap](../roadmap.md).
