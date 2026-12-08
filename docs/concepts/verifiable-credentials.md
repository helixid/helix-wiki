---
id: verifiable-credentials
title: Agent Credentials
sidebar_label: Agent Credentials
sidebar_position: 3
description: The credentials an agent holds, where they are published, who issues them, and how a service checks them on each call.
---

# Agent Credentials

A **Verifiable Credential (VC)** is a signed statement by an issuer about a subject. HelixID follows the [W3C VC Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/).

An agent's credentials are long-lived and issued once. What the agent signs fresh for every call is a short **request proof**: a signature over that one request, made with the agent's key.

## Credential types

| Type | How many | Says |
| --- | --- | --- |
| `AgentIdentityCredential` | One per agent | Who the agent is and which account stands behind it |
| `CapabilityAttestationCredential` | One per scope | That the agent may use that one scope |

Both are published on the agent's **Entity Card** (`card.json`), which is reachable from the agent's DID document. A service does not receive them from the agent: it reads the card.

A [grant](./delegation.md) is a third kind of credential. It is a signed delegation for one service, and the agent carries it with the request.

## Who issues the identity credential

The agent's identity credential is issued by its **account's DID**: the `controller` named in the agent's DID document. It is not issued by HelixID.

Its revocation entry sits on the account's status list. That list is signed with the account's key and hosted by the HelixID API. A verifier accepts the list behind an agent's card when it is signed by that controller.

On the open-source server the controller is the issuer DID from the environment: `HELIX_ISSUER_DID`, with its key in `HELIX_SIGNING_KEY`.

## Scopes

Scopes are plain strings. HelixID does not impose a vocabulary or a format: `read:orders`, `flights.book` and `orders:admin` are all valid. A scope may not contain whitespace or commas, is at most 255 characters, and is compared exactly — there are no wildcards and no hierarchy.

The service owns its own catalog, since only it knows what its tools do.

Three scope sets matter when a call is verified:

- **The agent's attestations** — the scopes its `CapabilityAttestationCredential`s cover.
- **The grant's allowed action** — what the last hop of the grant allows, when the agent acts under a grant.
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

The `signer` holds the agent's key or reaches it. With a Helix-held key it is a `HelixCustodialSigner`; with the agent's own key it is an `EnvSigner`. See [Choosing key custody](../get-started/installation-and-modes.md#choosing-key-custody).

## What verification checks

The service verifies in its own process, with the gate from [`@helixid/mcp-middleware`](../integrations/mcp.md) or `helix_mcp_middleware`. The verifier resolves the agent's DID document and card, then checks:

1. **The request proof** — the signature against the agent's DID public key, the audience, the request body, the nonce and the 60-second window
2. **The attestations** on the agent's card
3. **The grant**, when one is carried — every hop's signature, and that no hop allows more than its parent
4. **Revocation status** of the credentials and of every hop

The HelixID API is not asked per call. `POST /v1/verify` exists on the API for callers that want HelixID to run the same verifier.

## Credential lifecycle

| Step | API | SDK |
| --- | --- | --- |
| Fetch | `GET /v1/vcs/:vcId` | `HelixClient.getVC()` |
| List | `GET /v1/vcs` | `HelixClient.listVCs()` |
| Check status | `GET /v1/vcs/:vcId/status` | `HelixClient.checkVCStatus()` → `active` / `revoked` / `expired` |
| Renew | `POST /v1/vcs/:vcId/renew` | `HelixClient.renewVC()` |
| Revoke | `POST /v1/vcs/:vcId/revoke` | `HelixClient.revokeVC()` |

Revoke and renew require the `x-admin-api-key` header on a self-hosted server. Renewal issues a **new** credential from an existing one.

## JSON-LD context

<span className="helix-badge helix-badge--planned">Planned</span>

Issued HelixID VCs reference two contexts: `https://www.w3.org/ns/credentials/v2` (hosted by W3C) and a HelixID-specific context that is **not yet hosted**.

Today verification uses local canonical JSON signing and does not fetch the custom context, so local and self-hosted flows work. Hosting it is required before HelixID can claim full public JSON-LD/VC ecosystem interoperability. See the [Roadmap](../roadmap.md).
