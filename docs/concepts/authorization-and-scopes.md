---
id: authorization-and-scopes
title: Authorization & Scopes
sidebar_label: Authorization & Scopes
sidebar_position: 6
description: What enforces authorization today — effective scopes, per-tool scope maps, replay protection — and where policy engines fit.
---

# Authorization & Scopes

Verification answers *"is this request genuine, and are the credentials behind it current?"* Authorization answers *"do they permit this particular call?"* The gate does both, in that order, before the tool runs.

:::note[Verified ≠ trusted]
Verification is necessary but not sufficient. A perfectly valid credential can still be the wrong credential for the action being attempted. A verified caller is not an authorized one until its scopes cover the tool.
:::

## Effective scopes

A caller's **effective scopes** are an intersection of three sets:

| Set | Where it comes from |
| --- | --- |
| The agent's verified attestations | One `CapabilityAttestationCredential` per scope, on the agent's Entity Card |
| The allowed action of the grant's last hop | The grant the agent carries with the request |
| The service's catalog | The scopes the service names on its tools |

An agent is allowed a scope only when all three allow it. A grant cannot add a scope the agent is not attested for, and neither can add a scope the service does not offer.

### Acting without a grant

An agent can call a service on its own attestations, with no grant. This is **own authority**. Its effective scopes are then its attestations that are in the service's catalog.

A tool that needs the user's consent sets `requireDelegation`. A call to that tool without a grant is not allowed on own authority.

## Per-tool scopes

The gate maps each tool to the scopes it needs:

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
helixMcpGate({
  resource: 'https://orders.example.com/mcp',
  verifier: { serviceDid: 'did:web:orders.example.com' },
  toolScopes: {
    lookup_order: ['orders:read'],
    refund_order: ['orders:admin'],
  },
  tools: { refund_order: { requireDelegation: true } }, // needs the user's consent
})
```

</TabItem>
<TabItem value="py" label="Python">

```python
HelixMcpGate(
    mcp_app,
    resource="https://orders.example.com/mcp",
    verifier=LocalVerifierOptions(service_did="did:web:orders.example.com"),
    tool_scopes={
        "lookup_order": ["orders:read"],
        "refund_order": ["orders:admin"],
    },
    tools={"refund_order": {"require_delegation": True}},  # needs the user's consent
)
```

</TabItem>
</Tabs>

The map is deny by default: a tool that is not in it is refused. A listed tool needs every scope in its list. See [MCP Integration](../integrations/mcp.md).

The framework adapters add a convenience on the agent side: **LangChain / CrewAI** `filterToolsByScope(tools, client, agentDid)` (and its Python counterparts) drops tools the agent has no scope for, so the model is never offered a tool it cannot use. See [LangChain](../integrations/langchain.md) and [CrewAI](../integrations/crewai.md). Filtering is not enforcement; the gate is.

## When the agent is not yet authorized

An agent that has a DID but no grant for a tool still sends a signed request proof. The service answers `needs_authorization` with a consent link. The user approves, and the agent retries with the resume token it was given.

A `401` is only for callers with no DID.

## Scope vocabulary is the service's

HelixID does not impose a scope vocabulary or format. Scopes are plain strings — `read:orders`, `flights.book`, `orders:admin` — compared exactly, with no wildcards and no hierarchy. The limits are in [Agent Credentials](./verifiable-credentials.md#scopes).

The service owns its catalog, because only it knows what its tools do.

## Replay protection

A request proof is single-use. It carries a nonce, and the verifier refuses a nonce it has already seen. A proof also lives 60 seconds at most, and it is bound to one request body, so it cannot be reused for a different call.

## Service binding

A request proof is bound to one service through its audience, the service's DID. The verifier refuses a proof whose audience is not its own DID, so a proof signed for one service is not accepted by another. A grant is bound the same way: it names the service it is for.

## Policy engines

<span className="helix-badge helix-badge--parked">Parked</span>

An Open Policy Agent (OPA) integration — Rego rules for scope, expiry, rate-limit, and ABAC checks decoupled from application code — is valid product scope but is **not shipped**. It is currently parked.

The reasoning: the core trust path is already enforced in code (request proof, credential signatures, expiry, revocation, service binding, delegation constraints). OPA is a business-policy layer, not a crypto/trust layer, so it can wait until there are clearer service-owner policy requirements. Adding it now would introduce sidecar operations, policy authoring, deployment docs, and failure-mode design before they are needed.

The constraints already agreed for when it does land:

- OPA must run **only after** HelixID's cryptographic verification succeeds.
- It must **never replace** signature, expiry, revocation, DID resolution, or delegation-chain checks.
- Policy inputs must be structured and schema-validated.
- `OPA_ENABLED=false` must cleanly bypass policy checks for local and self-hosted development.

Until then, business rules live in your own tool code, after the gate has let the call through. See the [Roadmap](../roadmap.md).
