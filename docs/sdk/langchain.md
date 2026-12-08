---
id: langchain
title: "@helixid/langchain"
sidebar_label: "@helixid/langchain"
sidebar_position: 4
description: LangChain and LangGraph tool wrapper that signs each MCP request, and scope-based tool filtering.
---

# `@helixid/langchain`

HelixID adapter for **LangChain and LangGraph**. It lets a wrapped tool sign each MCP request it sends with a fresh request proof, and it filters the tool list by the scopes the agent holds.

```bash
npm install @helixid/langchain @helixid/sdk-js
```

`@langchain/core` is declared as an **optional peer dependency**. This page describes `@helixid/langchain` 1.0.2.

## Exports

| Export | Purpose |
| --- | --- |
| `HelixIDToolWrapper(tool, options)` | Wraps a structured tool (anything with `_call`). While the wrapped tool runs, the requests it sends can be signed with `signCurrentRequest()`. The tool's input is passed through unchanged. |
| `signCurrentRequest(call)` | Inside a wrapped tool call: returns the MCP request `{ method, params }` with a fresh request proof at `params._meta["org.kya-os/request-proof"]` and, when a chain is set, the chain at `params._meta["org.kya-os/delegation-chain"]`. Rejects outside a wrapped call. |
| `filterToolsByScope(tools, client, agentDid)` | Keeps the tools the agent has a scope for. See [below](#filtertoolsbyscope). |

Types: `HelixIDToolWrapperOptions` (alias `LangChainMiddlewareOptions`), `RequestSigner`, `StructuredToolLike`, `StructuredTool`.

## `HelixIDToolWrapperOptions`

| Option | Required | Purpose |
| --- | --- | --- |
| `signer` | Yes | The agent's signer (`kyaos.Signer`): `HelixCustodialSigner` for a Helix-held key, `EnvSigner` for the agent's own key. |
| `audience` | Yes | The DID of the service the tool calls. The proof is valid at that service only. |
| `chain` | No | The service visas (grants, `DelegationCredential`) the agent acts under: the delegation chain, root to leaf, or a function (sync or async) returning the current one. Read at every call. Leave it out when the agent acts on its own base visas (capability attestations). |
| `cnfJkt` | No | The RFC 7638 thumbprint of the key an OAuth access token is bound to, carried as `cnf.jkt`. |

Under the hood each call is `kyaos.withRequestProof(call, signer, { audience, chain, cnfJkt })` from [`@helixid/sdk-js`](./sdk-js.md#the-request-proof). No headers are added.

## Usage

```typescript
import { HelixCustodialSigner } from '@helixid/sdk-js';
import { HelixIDToolWrapper, signCurrentRequest } from '@helixid/langchain';

// Reads HELIX_AGENT_DID and HELIX_API_KEY. For the agent's own key: await EnvSigner.fromEnv().
const signer = new HelixCustodialSigner();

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

Each request gets its own proof, bound to that request's body and to the service. The signer is held in an `AsyncLocalStorage` for the duration of the call, so nothing about identity appears in the tool input or in the model's arguments.

An agent that talks to MCP services through the official MCP client can skip the wrapper and connect with `helixTransport` from [`@helixid/sdk-js`](./sdk-js.md#the-signing-transport-for-the-mcp-client), which also handles consent.

## `filterToolsByScope`

`filterToolsByScope<T>(tools: T[], client: HelixClient, agentDid: string): Promise<T[]>` keeps tools the agent has no scope for out of the model's choices, so the model never proposes a call that is going to be refused.

- It calls `client.listVCs({ subjectDid: agentDid, status: 'active' })` and takes the `scopes` of the first active credential returned. The `HelixClient` must be allowed to list credentials (on a self-hosted server, the admin key).
- With no active credential it throws `No active credential for this agent. Run onboarding first.`
- A tool with no `metadata.requiredScope` is kept. A tool with one is kept when that scope, or the tool's name, is among the scopes.

Filtering is a convenience for the model, not a security boundary: the service still verifies each request and enforces scopes. See [LangChain Integration](../integrations/langchain.md).

:::note[Removed]
`currentHelixVPHeaders()` and `encodeBase64UrlJson()` are gone (1.0.0), with the `X-Helix-VP` header: use `signCurrentRequest()`. `HelixIDMiddleware` was replaced by `HelixIDToolWrapper` (0.4.0). The wrapper options no longer take `client`, `agentDid`, `targetService` or `userDid`; they take `signer`, `audience`, `chain` and `cnfJkt`.
:::
