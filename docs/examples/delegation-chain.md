---
id: delegation-chain
title: Delegation Chain
sidebar_label: Delegation Chain
sidebar_position: 4
description: A standalone script in which one agent delegates part of its grant to another.
---

# Delegation Chain

[`examples/delegation-demo.ts`](https://github.com/helixid/helixid/tree/main/examples/delegation-demo.ts) is the smallest complete picture of agent-to-agent delegation: a planner agent passes one scope of its grant to a research agent, and the research agent is accepted for that scope and refused for the rest.

## Running it

It needs a running API and the admin key, for set-up. From the repository root:

```bash
HELIX_API_URL=http://localhost:3000 \
HELIX_ADMIN_API_KEY=your-admin-key \
pnpm example:delegation-demo
```

## The shape of it

1. The script creates a service and two agents that hold their own keys, and runs `helix init` for each.
2. The planner gets a grant at the service (`POST /v1/grants`) that allows two scopes.
3. The planner signs a hop to the research agent with its own key, narrowed to **one** of those scopes.
4. The research agent calls the service. It signs its own request proof and carries the chain: root → planner → research.

## What to notice

- **The research agent is accepted for the delegated scope.** The service verifies its request proof and every hop of the chain.
- **It is refused for the scope the planner kept.** The hop never allowed it.
- **A hop wider than its parent is refused.** The script tries one, and the verifier answers `attenuation_violation`. A hop may allow what its parent allows or less, never more.
- **The delegating agent signs the hop.** The planner holds its own key, so it signs the hop itself; the API does not sign for it.
- **Nobody is asked at call time.** The service checks the chain from the request and each signer's public documents.

## Running it against real agents

[Use case 4 of the Travel Concierge demo](./travel-concierge.md) is the same mechanism with a UI in front of it: a Planner agent whose grant allows `read:catalog` + `write:orders` delegates only `read:catalog` to a Research agent, which can then search but not book.

## Related

- [Delegation & Grants](../concepts/delegation.md) — what the verifier enforces along the chain, and how hops are revoked
- [Who Issues What](../concepts/two-issuer-model.md) — the credentials an agent holds, and where a grant comes from
