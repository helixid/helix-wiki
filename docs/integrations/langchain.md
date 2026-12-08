---
id: langchain
title: LangChain / LangGraph
sidebar_label: LangChain / LangGraph
sidebar_position: 1
description: Wire HelixID into a LangChain or LangGraph agent so every tool call is signed with a request proof.
---

# LangChain / LangGraph

The LangChain adapter does two things: it lets each tool sign the requests it sends, and it hides tools the agent has no scope for. In TypeScript it is `@helixid/langchain` (1.0.2); in Python it is `helix_langchain`, part of the [Python SDK](../sdk/sdk-py.md#helix_langchain).

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```bash
npm install @helixid/langchain @helixid/sdk-js
```

</TabItem>
<TabItem value="py" label="Python">

```bash
pip install "helixid-sdk-py[langchain]"   # installs langchain-core; Python 3.10 or later
```

</TabItem>
</Tabs>

The agent needs a signer, its own DID and the DID of the service each tool calls.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { HelixCustodialSigner } from '@helixid/sdk-js';

// Helix-held key (the default on the hosted service): HelixID signs when the agent asks.
const signer = new HelixCustodialSigner({
  apiUrl: 'https://api.helixid.dev',
  did: process.env.HELIX_AGENT_DID!,
  apiKey: process.env.HELIX_API_KEY!, // this agent's API key
});
```

</TabItem>
<TabItem value="py" label="Python">

```python
import os
from helix_sdk import HelixCustodialSigner

# Helix-held key (the default on the hosted service): HelixID signs when the agent asks.
signer = HelixCustodialSigner(
    os.environ["HELIX_AGENT_DID"],
    api_url="https://api.helixid.dev",
    api_key=os.environ["HELIX_API_KEY"],  # this agent's API key
)
```

</TabItem>
</Tabs>

An agent that holds its own key builds the signer with `new kyaos.EnvSigner({ did })` (`kyaos.EnvSigner(did=...)` in Python) instead, which reads the key from `HELIX_SIGNING_KEY`. Nothing else on this page changes. See [Choosing key custody](../get-started/installation-and-modes.md#choosing-key-custody).

## Signing tool calls

`HelixIDToolWrapper(tool, options)` wraps a structured tool. Inside the tool, `signCurrentRequest(call)` returns the MCP request to send, with a fresh request proof in `params._meta`.

| Option | Meaning |
| --- | --- |
| `signer` | The agent's signer. It signs every request; no request carries the key |
| `audience` | The DID of the service the tool calls |
| `chain` | Optional. The delegation chain the agent acts under, root to leaf, or a function returning the current one. A function is read at every call |
| `cnfJkt` | Optional. The RFC 7638 thumbprint of the signing key, carried as `cnf.jkt` when the agent also sends an OAuth token bound to that key |

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { HelixIDToolWrapper, signCurrentRequest } from '@helixid/langchain';

const lookupOrder = {
  name: 'lookup_order',
  description: 'Look up an order by id',
  metadata: { requiredScope: 'orders:read' },
  async _call(input: { orderId: string }) {
    const request = await signCurrentRequest({ name: 'lookup_order', arguments: input });
    const res = await fetch('https://orders.example.com/mcp', {
      method: 'POST',
      headers: { 'content-type': 'application/json', accept: 'application/json, text/event-stream' },
      body: JSON.stringify({ jsonrpc: '2.0', id: 1, ...request }),
    });
    return res.text();
  },
};

const wrapped = HelixIDToolWrapper(lookupOrder, {
  signer,
  audience: 'did:web:orders.example.com', // the service's DID
  chain: () => currentChain(),            // optional: the grant the agent acts under
});
```

The wrapper returns a shallow copy of the tool with `_call` replaced (`{ ...tool, _call }`). Own properties such as `name`, `description` and `metadata` carry over; methods that live on a class prototype do not, so wrap a plain tool object, or check that the wrapped tool still has the methods your framework calls.

</TabItem>
<TabItem value="py" label="Python">

```python
import requests
from langchain_core.tools import BaseTool
from helix_langchain import helix_id_tool_wrapper, sign_current_request


class LookupOrder(BaseTool):
    name: str = "lookup_order"
    description: str = "Look up an order by id"
    metadata: dict = {"requiredScope": "orders:read"}

    def _run(self, order_id: str) -> str:
        request = sign_current_request({"name": "lookup_order", "arguments": {"orderId": order_id}})
        res = requests.post(
            "https://orders.example.com/mcp",
            headers={"accept": "application/json, text/event-stream"},
            json={"jsonrpc": "2.0", "id": 1, **request},
        )
        return res.text


wrapped = helix_id_tool_wrapper(
    LookupOrder(),
    signer=signer,
    audience="did:web:orders.example.com",  # the service's DID
    chain=current_chain,                    # optional: a list, or a function returning the current one
)
```

`helix_id_tool_wrapper(tool, *, signer, audience, chain=None, cnf_jkt=None)` returns a new `BaseTool` with the tool's `name`, `description` and `args_schema`, whose `_run` runs the original inside the signing context. It does not copy `metadata`.

</TabItem>
</Tabs>

Three things follow from this design:

- **One proof per request.** Each proof is bound to that request's body and to the service, carries a nonce, and lives 60 seconds at most.
- **Identity stays out of the tool input.** The signer is passed to the tool out of band, so nothing about it appears in the arguments the model writes or reads. Outside a wrapped call, `signCurrentRequest()` rejects (`sign_current_request()` raises `RuntimeError`), so an unwrapped tool cannot send an unsigned request by mistake.
- **A service visa is optional.** Without `chain`, the agent acts on its own base visas (capability attestations, `CapabilityAttestationCredential`). A tool that needs the user's consent answers `needs_authorization` with a link to the service's consent page; once the user approves, the agent carries the service visa (the user's grant, a `DelegationCredential`) as `chain`. See [Agents that are not yet authorized](./mcp.md#agents-that-are-not-yet-authorized).

The Python package also exports `HelixIDCallbackHandler(agent_did, audience)`. It signs nothing and is kept for logging only: a callback cannot hand a proof to the tool.

## Filtering tools by scope

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { filterToolsByScope } from '@helixid/langchain';

const allowed = await filterToolsByScope(tools, client, agentDid);
```

A tool is kept if it has no `metadata.requiredScope`, or if its `requiredScope` or its name is among the agent's scopes.

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_langchain import filter_tools_by_scope

allowed = filter_tools_by_scope(tools, client, agent_did)
```

A tool is kept if it names no required scope, or if that scope or its name is among the agent's scopes. The filter reads `metadata["requiredScope"]` (or `metadata["required_scope"]`), then a plain `required_scope` attribute. The wrapper does not copy `metadata`, so filter the original tools first, then wrap what is left.

</TabItem>
</Tabs>

`client` is a [`HelixClient`](../sdk/sdk-js.md#helixclient) ([Python](../sdk/sdk-py.md#helixclient)) that may list the agent's credentials: on a self-hosted server, one built with the admin key. A hosted API key cannot (`403 API_KEY_NOT_ALLOWED`). The filter makes one call, `GET /v1/vcs?subjectDid=<agent>&status=active`, and takes the scopes of the first active credential it returns. With no active credential it throws `No active credential for this agent. Run onboarding first.`

:::caution
The filter reads only the first active credential. An agent with several base visas (one per scope) may have tools hidden that the service would allow. Check what it keeps for your agent.
:::

This is worth doing even though the service enforces scopes anyway. Filtering removes tools from the model's choices entirely, so it never proposes a call that is going to be refused — which saves a round trip and keeps the model from reasoning its way around a wall it cannot see.

:::note[Filtering is convenience; verification is enforcement]
The filter runs in the agent's process. It does not take service visas into account, and it is not a security boundary. The service still verifies each request and enforces scopes on its own side — see [Authorization & Scopes](../concepts/authorization-and-scopes.md).
:::

## Marking a tool's required scope

```typescript
const refundOrder = new DynamicStructuredTool({
  name: 'refund_order',
  description: 'Refund an order in full',
  schema: refundOrderSchema,
  metadata: { requiredScope: 'orders:admin' },
  func: async (input) => { /* ... */ },
});
```

In Python, set `metadata={"requiredScope": "orders:admin"}` on the tool, or give it a `required_scope` attribute.

Use the same scope string the service checks. Scopes are compared as exact strings.

## The verifying side

The service receiving these calls puts [`helixMcpGate`](./mcp.md) (`HelixMcpGate` in Python) in front of its MCP endpoint. The gate verifies each request in the service's own process.

## A runnable example

`examples/framework-middleware` in the `helixid` server repository runs the TypeScript adapter against a live HelixID API.

```bash
pnpm example:middleware:setup
pnpm example:middleware:langchain
```

See [Examples](../examples/overview.md#framework-middleware) for the full setup.
