---
id: delegation
title: Delegation & Grants
sidebar_label: Delegation & Grants
sidebar_position: 5
description: How a grant is issued, how one agent passes a bounded part of it to another, and what the verifier enforces along the chain.
---

# Delegation & Grants

When Agent A spawns Agent B to do part of a job, B needs authority to act — and the service B calls needs to know that authority is real and bounded. That is the gap no API key can express: a key held by B says nothing about A having authorized it.

HelixID's answer is a **grant**: a chain of signed hops. The root hop gives an agent authority at one service. Each further hop passes part of that authority to another agent. When B calls the service, it carries the whole chain, and the service verifies every hop. Trust is transitive but bounded — B cannot exceed A's permissions.

## Issuing a grant

The root hop is issued with `POST /v1/grants`:

```bash
curl -X POST "$HELIX_API_URL/v1/grants" \
  -H "content-type: application/json" \
  -H "x-admin-api-key: $HELIX_ADMIN_API_KEY" \
  -d '{
    "issuer": "did:web:id.example.com:accounts:9c1e…",
    "invoker": "did:web:id.example.com:agents:4f7a…",
    "invocationTarget": "did:web:id.example.com:services:b2d0…",
    "allowedAction": ["read:catalog", "write:orders"]
  }'
```

| Field | Meaning |
| --- | --- |
| `issuer` | Who gives the authority: the party the agent acts for |
| `invoker` | The agent the grant is for |
| `invocationTarget` | The service the grant is for |
| `allowedAction` | The scopes the grant allows |
| `validUntil` | Optional. When the grant ends |

When a user gives consent, the root hop is created for them: see [the consent flow](./two-issuer-model.md#the-consent-flow).

## Delegating to another agent

A further hop is issued under an existing one with `POST /v1/grants/:id/hops`:

```bash
curl -X POST "$HELIX_API_URL/v1/grants/$HOP_ID/hops" \
  -H "content-type: application/json" \
  -H "x-admin-api-key: $HELIX_ADMIN_API_KEY" \
  -d '{
    "invoker": "did:web:id.example.com:agents:77aa…",
    "allowedAction": ["read:catalog"]
  }'
```

The new hop is signed with the key of the agent that holds the parent hop. An agent that holds its own key signs the hop itself. A few rules apply before anything is signed:

- **Scopes can only shrink.** `allowedAction` must be a subset of the parent hop's.
- **Depth must allow it.** The root agent's `maxDelegationDepth` must leave room for one more hop.

## Carrying the chain

The agent passes the chain, root to leaf, when it signs a request:

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
const request = await kyaos.withRequestProof(call, signer, {
  audience: serviceDid,
  chain, // the hops, root to leaf
});
```

</TabItem>
<TabItem value="py" label="Python">

```python
request = kyaos.with_request_proof(call, signer, audience=service_did, chain=chain)
```

</TabItem>
</Tabs>

`GET /v1/grants/:id/chain` returns the stored chain that ends at a hop.

## What the verifier enforces

Verification walks the entire chain, in the service's own process, and checks:

1. **Signature at every hop.** Each hop was signed by the party its parent delegated to.
2. **Scope subsetting.** A hop's allowed action must be a subset of its parent's. A delegation cannot introduce a scope the parent did not hold.
3. **The target.** The chain must name this service.
4. **Validity and revocation at every hop.** Every hop must be inside its validity window and unrevoked.
5. **The agent's own attestations.** The chain is intersected with what the agent's credentials attest.

A broken parent breaks the chain: if *any* hop is expired, revoked, tampered with or invalidly signed, the call is refused. There is no partial credit for a chain that is valid up to the last hop.

The **effective scopes** are the verified attestations ∩ the leaf hop's allowed action ∩ the service's catalog.

The chain check is computed from data inside the request plus each signer's public key — no party along the chain is asked to vouch for this request. That is the property a per-hop token exchange cannot give you; see [Comparisons](../comparisons/why-not-just-use.md).

## Depth limits

`maxDelegationDepth` is set when the agent is created.

**It defaults to `0`** — delegation is impossible unless the agent's owner explicitly allows it. That default is deliberate: an agent that was never meant to spawn helpers cannot be talked into it.

Set the value explicitly, and keep it small.

## Revoking

`DELETE /v1/grants/:id` revokes a hop and every hop below it. Revoking the root hop ends the whole grant. Revoking a hop further down leaves the hops above it untouched.

## Acting without a grant

An agent can also call a service on its own attestations, with no chain at all. This is **own authority**. A tool that needs the user's consent sets `requireDelegation`, and a call to it without a grant is answered with `needs_authorization` and a consent link. See [Authorization & Scopes](./authorization-and-scopes.md).

## Seeing it run

[Use case 4 of the Travel Concierge demo](../examples/travel-concierge.md) exercises this: a Planner agent whose grant allows `read:catalog` + `write:orders` delegates only `read:catalog` to a Research agent. Research can search through the delegated hop, but booking is refused — the hop never allowed `write:orders`.

There is also a standalone script, [`examples/delegation-demo.ts`](../examples/delegation-chain.md).
