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
| The agent's verified base visas | One base visa (a capability attestation, `CapabilityAttestationCredential`) per scope, on the agent's Entity Card, signed by its account |
| The allowed action of the last service visa (a grant, `DelegationCredential`) in the chain | The chain of service visas the agent carries with the request |
| The service's catalog | The scopes the service names on its tools (the gate passes every scope in `toolScopes`) |

An agent is allowed a scope only when all three allow it. A service visa cannot add a scope the agent has no base visa for, and neither can add a scope the service does not offer. When an agent started the chain with a hand-off, the result is also cut to the scopes that starting agent holds.

HelixID applies the same rule before a user is ever asked: a consent request for a scope the agent holds no active base visa for is refused with `403 CONSENT_GRANT_SCOPE_NOT_ALLOWED`.

### Acting without a service visa

An agent can call a service on its own base visas, with no service visa. This is **own authority**. Its effective scopes are then its base visas that are in the service's catalog.

Own authority applies only when the call carries no chain, its proof verified, and the agent's card names no `responsibleParty`. `createLocalVerifier` in `@helixid/mcp-middleware` allows it by default (`allowOwnAuthority: true`), and so does `LocalVerifierOptions` in `helix_mcp_middleware` (`allow_own_authority=True`). Pass `false` to turn it off. The lower-level verifier in `@helixid/sdk-js` (`kyaos.verifier.verify`) and in the Python SDK has it off unless asked.

A tool that needs the user's consent sets `requireDelegation` (Python `require_delegation`). Own authority does not count for that tool: a call without a service visa is answered with `needs_authorization` when the gate has that layer configured, and with `403 INSUFFICIENT_SCOPE` otherwise.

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

The framework adapters add a convenience on the agent side: a filter that drops tools the agent has no scope for, so the model is never offered a tool it cannot use. In TypeScript it is `filterToolsByScope(tools, client, agentDid)` from `@helixid/langchain`; in Python, `filter_tools_by_scope(tools, client, agent_did)` from `helix_langchain` and `filter_crewai_tools_by_scope` from `helix_crewai`. They read the agent's scopes through `HelixClient.listVCs` / `list_vcs`. See [LangChain](../integrations/langchain.md) and [CrewAI](../integrations/crewai.md). Filtering is not enforcement; the gate is.

## When the agent is not yet authorized

An agent that has a passport (its DID) but no service visa for a tool still sends a signed request proof. When the gate is set up with `createNeedsAuthorization`, it answers `needs_authorization` with:

- `authorizationUrl` — a link to the service's own login or consent page (with `createServiceLoginConsent`, the service signs its user in there and then sends them to HelixID's consent page);
- `resumeToken` — single use, bound to the agent, the tool and the scopes, valid for 600 seconds by default;
- `scopes`, `expiresAt` and a `message`.

The user approves, and the agent retries with the resume token and the new service visa. With the KYA-OS runtime (`createKyaOs`) the challenge comes back as a signed tool result (HTTP `200`); without it, as HTTP `403`. See [the consent flow](./two-issuer-model.md#the-consent-flow).

A `401` is only for a caller with no credential at all (`PROOF_MISSING`) or with a proof that does not verify (`PROOF_INVALID`). A verified caller whose scopes do not cover the tool gets `403`.

## Scope vocabulary is the service's

HelixID does not impose a scope vocabulary or format. Scopes are plain strings — `read:orders`, `flights.book`, `orders:admin` — compared exactly, with no wildcards and no hierarchy. The limits are in [Agent Credentials](./verifiable-credentials.md#scopes).

The service owns its catalog, because only it knows what its tools do.

## Replay protection

A request proof is single-use. It carries a nonce, and the verifier refuses a nonce it has already seen (`nonce_replayed`). A proof also lives 60 seconds at most (with 5 seconds of clock skew allowed), and it is bound to one request body through its request hash, so it cannot be reused for a different call.

The verifier keeps seen nonces in memory by default, which covers one process. A service that runs more than one instance must share the store: set `KYAOS_NONCE_STORE` to `redis` (with `KYAOS_REDIS_URL`) or `dynamo` (with `KYAOS_DYNAMO_TABLE`). See [MCP Integration](../integrations/mcp.md#replay).

## Service binding

A request proof is bound to one service through its audience, the service's DID. The verifier refuses a proof whose audience is not its own DID (`audience_mismatch`), so a proof signed for one service is not accepted by another. A service visa is bound the same way: it names the service it is for.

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
