---
id: delegation-chain
title: Delegation Chain
sidebar_label: Delegation Chain
sidebar_position: 4
description: A standalone script in which one agent hands part of what it holds to another, with a service visa it signs itself.
---

# Delegation Chain

[`examples/delegation-demo.ts`](https://github.com/helixid/helixid/tree/main/examples/delegation-demo.ts) is the smallest complete picture of agent-to-agent delegation: a planner agent hands one of its scopes to a research agent, and the research agent is accepted for that scope and refused for the rest.

Every service visa in the chain (a delegation link, `DelegationCredential`) is signed by the agent that hands work on, with its own key (`kyaos.handOff`). HelixID signs no service visa. It keeps a copy of each one and hosts its revocation entry on the signing agent's own status list, which that agent signs too.

## Running it

It needs a running API and the admin key, for set-up. From the repository root:

```bash
HELIX_API_URL=http://localhost:3000 \
HELIX_ADMIN_API_KEY=your-admin-key \
pnpm example:delegation-demo
```

`HELIX_API_URL` defaults to `http://localhost:3000`. Start the API as described in [Scripts (local API)](./overview.md#scripts-local-api).

## The shape of it

1. The script registers a service that offers two scopes, `read:catalog` and `write:orders`. It creates three agents that hold their own keys, a planner, a research agent and a booking agent, and runs `helix init` for each. All three hold base visas (capability attestations, `CapabilityAttestationCredential`) for both scopes.
2. The planner starts a hand-off to the research agent, narrowed to `read:catalog`. This is the first service visa in the chain, signed by the planner.
3. The research agent calls the service. It signs its own request proof and carries the chain.
4. The planner starts a second hand-off that includes `delete:orders`, a scope it does not hold, and the research agent calls with it.
5. The research agent tries to pass its chain on to the booking agent, asking for both scopes.

The service verifies each call through `POST /v1/verify` with a live status read, and accepts only a verdict whose `level` is `L3`. The script ends with `All four verdicts are as expected.`

## What to notice

- **The research agent is accepted for the delegated scope.** The service verifies its request proof and the service visa.
- **It is refused for the scope the planner kept** (`action_not_delegated`). The research agent holds a base visa for `write:orders` itself, but a call that carries a chain gets only what the chain allows.
- **A hand-off gives nothing the starting agent does not have.** The call carrying the `delete:orders` service visa is refused (`starting_agent_unauthorized`).
- **A service visa may only narrow.** When the research agent asks to pass on more than it was given, HelixID refuses to keep that service visa, so the hand-off fails before any call is made.
- **The delegating agent signs the service visa.** The planner holds its own key, so it signs the service visa and its own status list itself; the API does not sign for it.
- **Nobody is asked at call time.** The service checks the chain from the request and each signer's public documents.

## Running it against real agents

[Use case 4 of the Travel Concierge demo](./travel-concierge.md#use-case-4--delegated-agent) is the same mechanism with a UI in front of it: a Planner agent with base visas for `read:catalog` + `write:orders` hands only `read:catalog` to a Research agent, which can then search but not book.

A chain can also start with a user's consent instead of a hand-off. The [consent demo](./consent-demo.md) shows that case.

## Related

- [Delegation & Service Visas](../concepts/delegation.md) — what the verifier enforces along the chain, and how service visas are revoked
- [Who Issues What](../concepts/two-issuer-model.md) — what an agent holds, and where a chain comes from
