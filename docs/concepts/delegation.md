---
id: delegation
title: Delegation & Grants
sidebar_label: Delegation & Grants
sidebar_position: 5
description: How a chain of signed links starts, how one agent passes a bounded part of its authority to another, and what the verifier enforces along the chain.
---

# Delegation & Grants

When Agent A spawns Agent B to do part of a job, B needs authority to act — and the service B calls needs to know that authority is real and bounded. That is the gap no API key can express: a key held by B says nothing about A having authorized it.

HelixID's answer is a **grant**: a chain of signed links (`DelegationCredential`s). The first link gives an agent authority at one service. Each further link passes part of that authority to another agent. When B calls the service, it carries the whole chain, and the service verifies every link. Trust is transitive but bounded — B cannot exceed A's permissions.

## How a chain starts

HelixID never signs the first link. A chain starts in one of two ways:

| Start | Who signs the first link | `issuerType` | `onBehalfOf` |
| --- | --- | --- | --- |
| [User consent](./two-issuer-model.md#the-consent-flow) | The user, with a key HelixID keeps for that user at that service, when the user presses Allow | `user` | The user's DID |
| A hand-off the agent starts | The agent itself, with its own signer | `agent` | The agent's own DID |

Every further link carries `issuerType: agent` and keeps the first link's `onBehalfOf`, so the whole chain says whom it acts for. The gate's verifier requires both members on every link (`requireLinkOrigin`, on by default in `createLocalVerifier`).

A consent grant is one link, signed once, valid for the duration the user chose and never renewed.

## Handing work to another agent

An agent signs a link to another agent with `kyaos.handOff`. With no `chain`, it starts a hand-off of its own for one service. With a `chain` it holds (a user's consent, say), it adds a link under the last one, which must have been given to it.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { kyaos } from '@helixid/sdk-js'

const { link, chain } = await kyaos.handOff({
  helixUrl: 'https://api.helixid.dev',
  signer,                       // the agent handing on
  invoker: researchAgentDid,    // the agent the work goes to
  scopes: ['read:catalog'],
  chain: heldChain,             // omit to start a hand-off of your own…
  // serviceDid,                // …and then name the service instead
})
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_sdk import kyaos

handed = kyaos.hand_off(
    "https://api.helixid.dev",
    signer,                      # the agent handing on
    research_agent_did,          # the agent the work goes to
    ["read:catalog"],
    chain=held_chain,            # omit to start a hand-off of your own...
    # service_did=service_did,   # ...and then name the service instead
)
chain = handed["chain"]
```

</TabItem>
</Tabs>

What happens:

1. The SDK checks the depth limits first: the agent's own, and those of every agent that signed a link of the chain it passes on, read from the attestations on their cards. A link that would go too deep is never signed (`HandOffError` with step `depth`).
2. The agent claims an entry on its own status list: `POST /v1/status-list/entries`, in a request it signs.
3. It signs the link with its own signer. With its own key it also signs its own status list; HelixID signs the list for a key it holds.
4. It hands HelixID a copy: `POST /v1/status-list/links`, in a request it signs. HelixID keeps the copy only when it verifies, the signer is the link's issuer, the entry is the signer's own and unused, a first link names the agent as `onBehalfOf`, and a link under another names an active stored parent given to the signer, keeps its `onBehalfOf`, does not widen it, stays within depth, and is not to a revoked agent.

The receiving agent carries `chain`, which ends with the new link. A link of the agent's own lasts one hour by default; a link under a chain lasts as long as its parent unless `validUntil` says less.

## Adding a link under a stored one

When HelixID holds the key of the agent that holds a link (a Helix-held key), it can sign the next link for it:

```bash
curl -X POST "$HELIX_API_URL/v1/grants/$LINK_ID/hops" \
  -H "content-type: application/json" \
  -H "x-admin-api-key: $HELIX_ADMIN_API_KEY" \
  -d '{
    "invoker": "did:web:id.example.com:agents:77aa…",
    "allowedAction": ["read:catalog"]
  }'
```

| Field | Meaning |
| --- | --- |
| `invoker` | The agent the new link is for |
| `allowedAction` | The scopes it allows: never more than the parent link |
| `caveats` | Optional |
| `validUntil` | Optional. Default: the parent link's end |

The new link is signed with the key of the agent the parent link was given to, never by HelixID's own key. It is refused before anything is signed when the new invoker's DID is deactivated (`DID_DEACTIVATED`), when it would go deeper than an agent above it allows (`400 MAX_DELEGATION_DEPTH_EXCEEDED`), or when it would widen the chain (`400 DELEGATION_CHAIN_INVALID`). The answer is `201 {hop, chain}`.

On a self-hosted server these routes need the admin key; on the hosted service an account acts on the links its own agents hold. An agent with its own key uses `kyaos.handOff` with its `chain` instead.

## Carrying the chain

The agent passes the chain, first link to last, when it signs a request:

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
const request = await kyaos.withRequestProof(call, signer, {
  audience: serviceDid,
  chain, // the links, first to last
});
```

</TabItem>
<TabItem value="py" label="Python">

```python
request = kyaos.with_request_proof(call, signer, audience=service_did, chain=chain)
```

</TabItem>
</Tabs>

The chain travels in `params._meta["org.kya-os/delegation-chain"]`, at most 10 links. `GET /v1/grants/:id/chain` returns the stored chain that ends at a link.

## What the verifier enforces

Verification walks the entire chain, in the service's own process, and checks:

1. **Signature at every link.** Each link was signed by the party its parent delegated to.
2. **Scope subsetting.** A link's allowed action must be a subset of its parent's. A delegation cannot introduce a scope the parent did not hold.
3. **The target.** The chain must name this service.
4. **Validity and revocation at every link.** Every link must be inside its validity window and unrevoked.
5. **Link origin.** Every link names `onBehalfOf` and `issuerType`, and `onBehalfOf` is the first link's issuer (`link_origin_mismatch`).
6. **The starting party.** A chain a user started must begin with a key that publishes no Entity Card. A chain an agent started must begin with an agent that publishes a card, is not revoked, and holds every scope its first link hands on (`starting_agent_unauthorized`).
7. **Depth limits.** Every agent that signed a link must allow the links below it (see below).
8. **The calling agent's own attestations.** The chain is intersected with what the calling agent's attestations allow.

A broken parent breaks the chain: if *any* link is expired, revoked, tampered with or invalidly signed, the call is refused. There is no partial credit for a chain that is valid up to the last link.

The **effective scopes** are the verified attestations ∩ the last link's allowed action ∩ the service's catalog. For a chain an agent started, they are also cut to the scopes that starting agent holds.

The chain check is computed from data inside the request plus each signer's public key and published card — no party along the chain is asked to vouch for this request. That is the property a per-hop token exchange cannot give you; see [Comparisons](../comparisons/why-not-just-use.md).

## Depth limits

`maxDelegationDepth` is set when the agent is created: a whole number from `0` to `5`. HelixID writes it into every capability attestation of the agent (`credentialSubject.maxDelegationDepth`).

**It defaults to `0`** — delegation is impossible unless the agent's owner explicitly allows it. That default is deliberate: an agent that was never meant to spawn helpers cannot be talked into it.

The limit is how many links may sit below the agent in a chain, counting the link it signs itself: `0` means it signs none, `1` means it may hand work on once with nothing passed on below that, and so on. The verifier reads it from the card of every agent that signed a link and takes the smallest value among that agent's attestations. A link that goes deeper is refused with `delegation_depth_exceeded`; an agent whose attestations name no limit is refused with `delegation_depth_unknown`. The SDK's `handOff` runs the same check before it signs, and HelixID runs its own when it signs or stores a link.

Set the value explicitly, and keep it small.

## Revoking

`DELETE /v1/grants/:id` revokes a link and every link below it. Revoking the first link ends the whole grant. Revoking a link further down leaves the links above it untouched. A user's consent grant is revoked by [withdrawing consent](./two-issuer-model.md#the-consent-flow). Revoking an agent revokes every link it issued, each with everything below it. See [Revocation](./revocation.md).

## Acting without a grant

An agent can also call a service on its own attestations, with no chain at all. This is **own authority**. A tool that needs the user's consent sets `requireDelegation`, and a call to it without a grant is answered with `needs_authorization` and a consent link. See [Authorization & Scopes](./authorization-and-scopes.md).

## Seeing it run

[Use case 4 of the Travel Concierge demo](../examples/travel-concierge.md) exercises this: a Planner agent whose grant allows `read:catalog` + `write:orders` delegates only `read:catalog` to a Research agent. Research can search through the delegated link, but booking is refused — the link never allowed `write:orders`.

There is also a standalone script, [`examples/delegation-demo.ts`](../examples/delegation-chain.md).
