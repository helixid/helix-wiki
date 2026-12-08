---
id: langchain
title: "@helixid/langchain"
sidebar_label: "@helixid/langchain"
sidebar_position: 4
description: LangChain and LangGraph tool wrapper and scope-based tool filtering.
---

# `@helixid/langchain`

HelixID adapter for **LangChain and LangGraph**. It lets a wrapped tool sign each MCP request it sends with a fresh request proof, and it filters the tool list by the scopes the agent actually holds.

```bash
npm install @helixid/langchain @helixid/sdk-js
```

`@langchain/core` is declared as an **optional peer dependency**. This page describes `@helixid/langchain` 1.0.0.

## Exports

| Export | Purpose |
| --- | --- |
| `HelixIDToolWrapper(tool, options)` | Wraps a structured tool. While the wrapped tool runs, the requests it sends can be signed with `signCurrentRequest()`. The tool's input is unchanged. |
| `signCurrentRequest(call)` | Inside a wrapped tool call: returns the MCP request with a fresh request proof (and the grant's chain, when given) in `params._meta`. Rejects outside a wrapped call. |
| `filterToolsByScope(tools, client, agentDid)` | Keeps the tools whose `metadata.requiredScope` (or whose name) is among the agent's scopes. Tools with no `requiredScope` are kept. |

Types: `HelixIDToolWrapperOptions` (alias `LangChainMiddlewareOptions`), `StructuredToolLike`, `StructuredTool`.

## `HelixIDToolWrapperOptions`

| Option | Required | Purpose |
| --- | --- | --- |
| `signer` | Yes | The agent's signer: `HelixCustodialSigner` for a Helix-held key, `EnvSigner` for the agent's own key. |
| `audience` | Yes | The DID of the service the tool calls. The proof is valid at that service only. |
| `chain` | No | The grant the agent acts under: the delegation chain, root to leaf, or a function returning the current one. |

## Usage

```typescript
import { HelixCustodialSigner } from '@helixid/sdk-js';
import { HelixIDToolWrapper, signCurrentRequest } from '@helixid/langchain';

const signer = new HelixCustodialSigner({
  apiUrl: 'https://api.helixid.dev',
  did: process.env.AGENT_DID!,
  apiKey: process.env.HELIX_API_KEY!, // this agent's API key
});

const lookupOrder = {
  name: 'lookup_order',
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
  audience: 'did:web:orders.example.com',
});
```

Each request gets its own proof, bound to that request's body and to the service. Nothing about identity appears in the tool input, so it stays out of the model's arguments.

`filterToolsByScope()` is worth using alongside the wrapper: it keeps tools the agent has no scope for out of the model's choices entirely, so the model never proposes a call that is going to be refused. See [LangChain Integration](../integrations/langchain.md).

:::note[Removed]
`currentHelixVPHeaders()` and `encodeBase64UrlJson()` are gone, with the `X-Helix-VP` header: use `signCurrentRequest()`. The wrapper options no longer take `client`, `agentDid`, `targetService` or `userDid`; they take `signer`, `audience` and `chain`. `HelixIDMiddleware` was removed earlier.
:::
