---
id: introduction
title: Introduction
sidebar_label: Introduction
sidebar_position: 1
slug: /
description: What HelixID is, the problem it solves, and how an agent proves what it is allowed to do.
---

# HelixID

**Verifiable identity and authorization for AI agents.** Any service can check who an agent is and what it is allowed to do, without calling the agent's issuer to ask.

HelixID replaces shared API keys with scoped, revocable, auditable credentials. It is built on [W3C Verifiable Credentials 2.0](https://www.w3.org/TR/vc-data-model-2.0/) and [W3C DIDs 1.0](https://www.w3.org/TR/did-core/), and is Apache-2.0 licensed.

:::note[Positioning, stated precisely]
HelixID does not replace OAuth or your identity provider. Inside one organization they work well: use them. HelixID is for the moment an agent crosses into a service owned by someone else — cross-organization trust, delegation chains, and credentials a third party can audit. See [Why not just use OAuth?](../comparisons/why-not-just-use.md).

It is a trust primitive built on open standards, not a SaaS wrapper. Everything described in these docs is open source and self-hostable.
:::

## The Problem

AI agents are authenticating with static API keys and bearer tokens — credentials designed for humans clicking through OAuth consent screens, not autonomous software making thousands of cross-boundary decisions per hour.

This breaks in predictable ways:

- **No delegation chain.** When Agent A spawns Agent B to call Service C, there's no standard way to prove B is authorized to act on A's behalf.
- **No scoped authority.** API keys are all-or-nothing. An agent that needs read access to one table gets the same key as one that needs admin access to everything.
- **No cross-org trust.** When your agent calls a third-party service, both sides rely on shared secrets and manual API key exchange. There's no way to verify authority without bilateral integration.
- **No revocation that works.** Revoking a compromised agent means rotating keys across every service it touched.
- **No audit trail.** "Who authorized this agent to do that?" is answered by grepping logs, not cryptographic proof.

A static key cannot say which agent is holding it, who allowed it, or what it is meant to do. HelixID gives every agent a DID instead: a portable, verifiable, revocable identity that works across organizational boundaries without the two sides building an integration first.

## How It Works

In one sentence: **an agent signs every request with its own key, the service it calls verifies the signature and the agent's credentials before acting, and every decision is recorded.**

| | What it is | Says |
| --- | --- | --- |
| **DID** | The agent's identifier, with its public key in a DID document | Who the agent is, and which domain and account stand behind it |
| **Agent credentials** | One `AgentIdentityCredential` and one `CapabilityAttestationCredential` per scope, published on the agent's Entity Card (`card.json`) | What the agent may do at most |
| **Grant** | A signed delegation, issued for one service | What the agent may do at that service, and for whom |
| **Request proof** | A signature over one request, made with the agent's key | That this request really comes from that agent, for this service, right now |

A grant can never widen what the agent's credentials attest, and the agent can never act for a user beyond what that user approved.

| Step | What happens |
| --- | --- |
| **1. Identity** | The agent is created. It gets a DID, a key, and its credentials. The credentials are published on its Entity Card, which is reachable from its DID document. |
| **2. Grant** | When the agent is to act for a user, the user approves it once. The approval is a signed grant for that agent at that service. |
| **3. Sign** | For each call, the agent signs a request proof. The proof is bound to that one request body and that one service, carries a nonce, and lives 60 seconds at most. |
| **4. Check** | The service verifies the proof in its own process. It resolves the agent's DID document and card, and checks the proof, the credentials, the grant and revocation status. The HelixID API is not asked per call. |
| **5. Act and record** | Allowed → the tool runs. Denied → an error, and the action never happens. Either way it is written to the audit log. |

Step 4 is what makes this work across organizations that have no prior integration with each other. It is also the claim most worth stating precisely — see [What "Offline Verification" Actually Means](../concepts/offline-verification.md).

**Revocation** flips one bit in a signed status list. The credential stops verifying everywhere, mid-task, and nothing else has to be rotated.

## What HelixID Does

HelixID is a **5-layer trust stack** for AI agents, not just an identity library:

| Layer | What It Does | How |
| --- | --- | --- |
| **1. Identity** | Every agent gets a DID (Decentralized Identifier) bound to a cryptographic keypair | W3C DID (`did:web`) |
| **2. Authority** | Scoped credentials and grants that prove what an agent is allowed to do | W3C Verifiable Credentials with delegation chains |
| **3. Enforcement** | Runtime verification and authorization checks at execution boundaries | The MCP gate, verifying each request in-process |
| **4. Audit** | A record of issuance, consent, verification, authorization and action | The gate sends audit events by itself |
| **5. Revocation** | Revocation read as a static, cacheable document — no per-credential call to the issuer | W3C Bitstring Status List |

Each layer is covered in [Core Concepts](../concepts/trust-stack.md).

## Roles

HelixID is built around three distinct actors.

| Role | Who | What they do |
| --- | --- | --- |
| **Account owner** | The team building the AI product | Creates agents and services, decides their scopes, manages revocation |
| **AI Agent** | The autonomous software process | Signs a request proof for each call, and carries its grant |
| **Service Provider** | The API or MCP server the agent calls | Verifies each call, checks scopes, asks its users for consent |

### Account owner

The account owner creates agents in the console ([app.helixid.dev](https://app.helixid.dev)) or through the API, and chooses how each agent's key is held:

- **Helix-held key with Helix hosting.** This is the default for a new account. HelixID keeps the key and signs when the agent asks. HelixID also serves the agent's DID document and Entity Card.
- **Own key.** The agent holds its private key. It can also host its own DID document and card on its own domain.

Both are supported. See [Installation & Modes](./installation-and-modes.md#choosing-key-custody).

### AI Agent

The agent signs each MCP request and puts the proof in the request's `_meta`. The call itself is a normal MCP JSON-RPC `tools/call`, POSTed to the service's `/mcp`.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { HelixCustodialSigner, kyaos } from '@helixid/sdk-js'

// Helix-held key (the default): HelixID signs when the agent asks.
const signer = new HelixCustodialSigner({
  apiUrl: 'https://api.helixid.dev',
  did: process.env.AGENT_DID!,
  apiKey: process.env.HELIX_API_KEY!, // this agent's API key
})

// One proof per request, for this service only.
const request = await kyaos.withRequestProof(
  { name: 'lookup_order', arguments: { orderId: 'ORD-1001' } },
  signer,
  { audience: 'did:web:orders.example.com' }, // the service's DID
)
// request is { method: 'tools/call', params }: POST it to the service's /mcp
```

</TabItem>
<TabItem value="py" label="Python">

```python
import os
from helix_sdk import HelixCustodialSigner, kyaos

# Helix-held key (the default): HelixID signs when the agent asks.
signer = HelixCustodialSigner(
    os.environ["AGENT_DID"],
    api_url="https://api.helixid.dev",
    api_key=os.environ["HELIX_API_KEY"],  # this agent's API key
)

# One proof per request, for this service only.
request = kyaos.with_request_proof(
    {"name": "lookup_order", "arguments": {"orderId": "ORD-1001"}},
    signer,
    audience="did:web:orders.example.com",  # the service's DID
)
# request is {"method": "tools/call", "params": ...}: POST it to the service's /mcp
```

</TabItem>
</Tabs>

An agent that holds its own key builds the signer with `EnvSigner` instead. Nothing else changes. When the agent acts under a grant, it passes the grant's chain as `chain`.

### Service Provider

The service puts one gate in front of its MCP endpoint. The gate verifies every call in the service's own process.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { helixMcpGate } from '@helixid/mcp-middleware'

app.use(helixMcpGate({
  resource: 'https://orders.example.com/mcp',        // this server's MCP endpoint
  verifier: { serviceDid: 'did:web:orders.example.com' },
  toolScopes: {
    lookup_order: ['orders:read'],
    refund_order: ['orders:admin'],
  },
}))
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_mcp_middleware import HelixMcpGate, LocalVerifierOptions

app = HelixMcpGate(
    mcp_app,  # the MCP Streamable HTTP app
    resource="https://orders.example.com/mcp",
    verifier=LocalVerifierOptions(service_did="did:web:orders.example.com"),
    tool_scopes={
        "lookup_order": ["orders:read"],
        "refund_order": ["orders:admin"],
    },
)
```

</TabItem>
</Tabs>

The gate also accepts standard OAuth bearer tokens on the same server, so existing clients keep working. See [MCP Integration](../integrations/mcp.md).

## Standards & Ecosystem Alignment

HelixID builds on established and converging standards:

- **W3C Verifiable Credentials 2.0** (Recommendation, May 2025) — credential format
- **W3C Decentralized Identifiers 1.0** (Recommendation) — identity layer
- **W3C Bitstring Status List** — revocation
- **W3C AI Agent Protocol Community Group** (est. June 2025) — cross-origin agent communication
- **DIF Trusted AI Agents Working Group** — industry alignment
- **NIST NCCoE** — AI Agent Identity and Authorization (concept paper, Feb 2026)

## Next Steps

- **[Quick Start](./quick-start.md)** — the shortest ways in
- **[MCP Quickstart](./mcp-quickstart.md)** — protect an MCP server's tools in five minutes
- **[The 5-Layer Trust Stack](../concepts/trust-stack.md)** — the concepts, in order
- **SDK Reference** — [TypeScript](../sdk/sdk-js.md) and [Python](../sdk/sdk-py.md)
