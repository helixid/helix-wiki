---
id: quick-start
title: Quick Start
sidebar_label: Quick Start
sidebar_position: 2
description: Four ways to try HelixID — the two halves in code, the MCP quickstart, and two Docker demos.
---

# Quick Start

Four ways in, depending on what you want to see.

| Path | Time | Needs | Best for |
| --- | --- | --- | --- |
| **[The two halves in code](#the-two-halves-in-code)** | 5 min | Node or Python | Seeing what an agent sends and what a service checks |
| **[MCP quickstart](./mcp-quickstart.md)** | 5 min | Node + pnpm | Putting an MCP server behind per-tool scopes, with no HelixID server needed to start |
| **[Consent demo](../examples/consent-demo.md)** | ~10 min | Docker | Watching a **user** grant consent and following the audit trail — the best overview of what HelixID is for |
| **[Travel Concierge demo](../examples/travel-concierge.md)** | ~10 min | Docker + LLM key | A real LLM agent calling a protected MCP tool, plus revocation and delegation |

New here? Run the **[consent demo](../examples/consent-demo.md)** — it needs no API key and shows the whole identity → consent → verification → action → audit story end to end.

Both Docker demos are **self-contained**: clone one repository, `cd` into the demo, and `docker compose up --build`.

:::warning[Run one demo at a time]
The two TypeScript demos share ports `3000` and `8080`. Ports, sign-ins and troubleshooting for all four — including the Python variants — are in [Examples](../examples/overview.md#where-each-demo-listens).
:::

## The two halves in code

Every HelixID call has two halves. The agent signs the request. The service verifies it.

### Step 1 — Install

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```bash
npm install @helixid/sdk-js              # the agent
npm install @helixid/mcp-middleware      # the service
```

</TabItem>
<TabItem value="py" label="Python">

```bash
pip install helixid-sdk-py                     # the agent
pip install "helixid-sdk-py[mcp-middleware]"   # the service
```

</TabItem>
</Tabs>

### Step 2 — Create an agent

Create the agent in the console at [app.helixid.dev](https://app.helixid.dev). A new account uses a **Helix-held key with Helix hosting** by default: HelixID keeps the agent's key, signs when the agent asks, and serves the agent's DID document and Entity Card. The agent needs its DID and an API key. An API key is tied to one agent: it can only sign for that agent.

To hold the key yourself instead, see [Choosing key custody](./installation-and-modes.md#choosing-key-custody).

### Step 3 — The agent signs a request

The agent signs a proof for each request and puts it in the MCP request's `_meta`.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { HelixCustodialSigner, kyaos } from '@helixid/sdk-js'

const signer = new HelixCustodialSigner({
  apiUrl: 'https://api.helixid.dev',
  did: process.env.AGENT_DID!,
  apiKey: process.env.HELIX_API_KEY!, // this agent's API key
})

const serviceDid = 'did:web:orders.example.com' // the DID of the service being called
const request = await kyaos.withRequestProof(
  { name: 'lookup_order', arguments: { orderId: 'ORD-1001' } },
  signer,
  { audience: serviceDid },
)

// A normal MCP JSON-RPC call, POSTed to the service's /mcp
await fetch('https://orders.example.com/mcp', {
  method: 'POST',
  headers: { 'content-type': 'application/json', accept: 'application/json, text/event-stream' },
  body: JSON.stringify({ jsonrpc: '2.0', id: 1, ...request }),
})
```

</TabItem>
<TabItem value="py" label="Python">

```python
import os
import requests
from helix_sdk import HelixCustodialSigner, kyaos

signer = HelixCustodialSigner(
    os.environ["AGENT_DID"],
    api_url="https://api.helixid.dev",
    api_key=os.environ["HELIX_API_KEY"],  # this agent's API key
)

service_did = "did:web:orders.example.com"  # the DID of the service being called
request = kyaos.with_request_proof(
    {"name": "lookup_order", "arguments": {"orderId": "ORD-1001"}},
    signer,
    audience=service_did,
)

# A normal MCP JSON-RPC call, POSTed to the service's /mcp
requests.post(
    "https://orders.example.com/mcp",
    headers={"accept": "application/json, text/event-stream"},
    json={"jsonrpc": "2.0", "id": 1, **request},
)
```

</TabItem>
</Tabs>

The proof is bound to this one request body and this one service. It carries a nonce and lives 60 seconds at most. A proof signed for one service is refused by another.

### Step 4 — The service verifies it

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { helixMcpGate } from '@helixid/mcp-middleware'

app.use(helixMcpGate({
  resource: 'https://orders.example.com/mcp',
  verifier: { serviceDid: 'did:web:orders.example.com' },
  toolScopes: { lookup_order: ['orders:read'] },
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
    tool_scopes={"lookup_order": ["orders:read"]},
)
```

</TabItem>
</Tabs>

The gate verifies in the service's own process. It resolves the agent's DID document and Entity Card, and checks the proof, the agent's credentials and their revocation status. The HelixID API is not asked per call.

This path has the agent acting on its own credentials. To act for a **user**, the agent needs that user's grant — see [Delegation & Grants](../concepts/delegation.md), or run the consent demo below.

## The two Docker demos

Both demos are documented in full under [Examples](../examples/overview.md):

- **[Demo A — user consent across two services](../examples/consent-demo.md)** — a travel agent books a flight and a hotel from two independent service providers, each with its own `did:web` identity and its own consent. No LLM API key required.
- **[Demo B — LLM agent with a protected MCP tool](../examples/travel-concierge.md)** — a real LLM travel agent signs each call to a protected MCP booking tool. Also covers revocation and agent-to-agent delegation.

## Building your own integration

The demos run the full trust chain for you. If you're wiring HelixID into your own agent or service, start with [Installation & Modes](./installation-and-modes.md), then:

- [Framework Integrations](../integrations/mcp.md) — MCP middleware, LangChain/LangGraph and CrewAI
- SDK Reference — [TypeScript](../sdk/sdk-js.md) and [Python](../sdk/sdk-py.md)
- [Self-Hosting & Deployment](../self-hosting/self-hosted-vs-cloud.md) — running the server yourself
