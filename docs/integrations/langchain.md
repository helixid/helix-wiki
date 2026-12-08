---
id: langchain
title: LangChain / LangGraph
sidebar_label: LangChain / LangGraph
sidebar_position: 1
description: Wire HelixID into a LangChain or LangGraph agent so every tool call is signed with a request proof.
---

# LangChain / LangGraph

The `@helixid/langchain` adapter does two things: it lets each tool sign the requests it sends, and it hides tools the agent has no scope for.

```bash
npm install @helixid/langchain @helixid/sdk-js
```

The agent needs a signer, its own DID and the DID of the service each tool calls.

```typescript
import { HelixCustodialSigner } from '@helixid/sdk-js';

// Helix-held key (the default): HelixID signs when the agent asks.
const signer = new HelixCustodialSigner({
  apiUrl: 'https://api.helixid.dev',
  did: process.env.AGENT_DID!,
  apiKey: process.env.HELIX_API_KEY!, // this agent's API key
});
```

An agent that holds its own key builds the signer with `new kyaos.EnvSigner({ did })` instead. Nothing else on this page changes. See [Choosing key custody](../get-started/installation-and-modes.md#choosing-key-custody).

## Signing tool calls

`HelixIDToolWrapper(tool, options)` wraps a structured tool. Inside the tool, `signCurrentRequest(call)` returns the MCP request to send, with a fresh request proof in `params._meta`.

```typescript
import { HelixIDToolWrapper, signCurrentRequest } from '@helixid/langchain';

const lookupOrder = {
  name: 'lookup_order',
  description: 'Look up an order by id',
  metadata: { requiredScope: 'read:orders' },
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

Three things follow from this design:

- **One proof per request.** Each proof is bound to that request's body and to the service, carries a nonce, and lives 60 seconds at most.
- **Identity stays out of the tool input.** The signer is passed to the tool out of band, so nothing about it appears in the arguments the model writes or reads. `signCurrentRequest()` rejects outside a wrapped call.
- **A grant is optional.** Without `chain`, the agent acts on its own attestations. A tool that needs the user's consent answers `needs_authorization` with a consent link; once the user approves, the agent carries the grant as `chain`.

## Filtering tools by scope

```typescript
import { filterToolsByScope } from '@helixid/langchain';

const allowed = await filterToolsByScope(tools, client, agentDid);
```

A tool is kept if it has no `metadata.requiredScope`, or if its `requiredScope` or its name is among the agent's scopes. `client` is a [`HelixClient`](../sdk/sdk-js.md#helixclient).

This is worth doing even though the service enforces scopes anyway. Filtering removes tools from the model's choices entirely, so it never proposes a call that is going to be refused — which saves a round trip and keeps the model from reasoning its way around a wall it cannot see.

:::note[Filtering is convenience; verification is enforcement]
`filterToolsByScope` runs in the agent's process. It does not take grants into account, and it is not a security boundary. The service still verifies each request and enforces scopes on its own side — see [Authorization & Scopes](../concepts/authorization-and-scopes.md).
:::

## Marking a tool's required scope

```typescript
const refundOrder = new DynamicStructuredTool({
  name: 'refund_order',
  description: 'Refund an order in full',
  schema: refundOrderSchema,
  metadata: { requiredScope: 'write:orders' },
  func: async (input) => { /* ... */ },
});
```

Use the same scope string the service checks. Scopes are compared as exact strings.

## The verifying side

The service receiving these calls puts [`helixMcpGate`](./mcp.md) in front of its MCP endpoint. The gate verifies each request in the service's own process.

## A runnable example

`examples/framework-middleware` in the `helixid` server repository runs the LangChain adapter against a live HelixID API.

```bash
pnpm example:middleware:setup
pnpm example:middleware:langchain
```

See [Examples](../examples/overview.md#framework-middleware) for the full setup.
