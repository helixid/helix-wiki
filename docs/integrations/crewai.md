---
id: crewai
title: CrewAI
sidebar_label: CrewAI
sidebar_position: 3
description: Wire HelixID into a CrewAI crew so every tool call is signed for the service it calls.
---

# CrewAI

The `helix_crewai` package does two things: it lets each tool sign the requests it sends, and it hides tools the agent has no scope for. It ships inside the [Python SDK](../sdk/sdk-py.md); CrewAI is Python-only, so there is no JavaScript counterpart. It exports `helix_id_crewai_tool`, `sign_current_request`, `filter_crewai_tools_by_scope` and the `RequestSigner` type.

```bash
pip install "helixid-sdk-py[crewai]"
```

The extra installs `crewai>=1.0` and needs Python 3.10 or later.

## Signing tool calls

```python
helix_id_crewai_tool(tool, *, signer, audience, chain=None, cnf_jkt=None) -> BaseTool
```

`helix_id_crewai_tool` wraps a `crewai.tools.BaseTool`. It returns a new tool whose `_run` runs the original's while the requests it sends can be signed with `sign_current_request()`. The tool's own arguments are unchanged.

| Argument | Meaning |
| --- | --- |
| `tool` | The tool to wrap. The wrapper keeps its `name`, `description` and `args_schema`. |
| `signer` | The agent's signer: `HelixCustodialSigner` for a Helix-held key, `EnvSigner` for the agent's own key. |
| `audience` | The DID of the service the tool calls. |
| `chain` | Optional. The service visa (a grant, `DelegationCredential`) the agent acts under: the delegation chain, root to leaf, or a function returning the current one, read at every call. |
| `cnf_jkt` | Optional. The RFC 7638 thumbprint of the signing key, carried as `cnf.jkt` when the agent also sends an OAuth token bound to that key. |

```python
from helix_crewai import helix_id_crewai_tool

protected = helix_id_crewai_tool(lookup_order, signer=signer, audience=service_did)
```

## How the proof reaches the service

Nothing about identity is put in the tool's arguments, so the model never sees it. For the duration of the call the signer is held in a context variable, and the tool signs the MCP request it is about to send:

```python
from helix_crewai import sign_current_request

request = sign_current_request({"name": "lookup_order", "arguments": {"orderId": order_id}})
# request["params"]["_meta"] now carries the request proof
```

The tool POSTs that request to the service's `/mcp` as a normal MCP JSON-RPC call. With `chain`, the request also carries `params._meta["org.kya-os/delegation-chain"]`. Outside a wrapped call the function raises `RuntimeError`, so an unwrapped tool cannot send an unsigned request by mistake.

## What is signed

- Each request gets its own proof. It is bound to that request's body and to `audience`, which must be the service's DID. It carries a nonce and lives 60 seconds at most.
- With a Helix-held key, the default on the hosted service, signing is a call to `POST /v1/agents/{did}/sign`: HelixID keeps the key. With the agent's own key, signing is local.
- With `chain`, the request also carries the agent's service visa. Without it, the agent acts on its own base visas (capability attestations, `CapabilityAttestationCredential`).

## Filtering tools by scope

```python
filter_crewai_tools_by_scope(tools, client, agent_did) -> list
```

CrewAI's `BaseTool` has no metadata field, so the filter reads a plain `required_scope` attribute. A tool without one is kept; a tool with one is kept when that scope, or the tool's name, is among the agent's scopes.

`client` is a [`HelixClient`](../sdk/sdk-py.md#helixclient) that may list the agent's credentials: on a self-hosted server, one built with the admin key. A hosted API key cannot (`403 API_KEY_NOT_ALLOWED`). The filter makes one call, `list_vcs(subject_did=agent_did, status="active")`, and takes the scopes of the first active credential it returns. With no active credential it raises `RuntimeError("No active credential for this agent. Run onboarding first.")`.

```python
from helix_crewai import filter_crewai_tools_by_scope

allowed = filter_crewai_tools_by_scope([lookup_order, refund_order], client, agent_did)
```

Filtering removes tools from the model's choices, so it does not propose a call that is going to be refused.

:::caution
The filter reads only the first active credential. An agent with several base visas (one per scope) may have tools hidden that the service would allow. Check what it keeps for your agent.
:::

:::note[Filter first, then wrap]
The wrapper does not copy `required_scope`. Run `filter_crewai_tools_by_scope` on the original tools and wrap what is left; a wrapped tool has no `required_scope`, so the filter would keep it.
:::

:::note[Filtering is convenience; verification is enforcement]
The filter runs in the agent's own process. It is not a security boundary. The service still verifies each request and enforces scopes on its side — see [Authorization & Scopes](../concepts/authorization-and-scopes.md).
:::

## A minimal end-to-end example

The agent side: define a tool, wrap it, and hand it to the crew.

```python
import os
import requests
from crewai import Agent
from crewai.tools import BaseTool
from helix_sdk import HelixCustodialSigner
from helix_crewai import helix_id_crewai_tool, sign_current_request

MCP_URL = os.environ["ORDERS_MCP_URL"]       # the orders service's /mcp
SERVICE_DID = os.environ["SERVICE_DID"]      # the orders service's DID
AGENT_DID = os.environ["HELIX_AGENT_DID"]


class LookupOrder(BaseTool):
    name: str = "lookup_order"
    description: str = "Look up an order by id."
    required_scope: str = "orders:read"

    def _run(self, order_id: str) -> str:
        request = sign_current_request({"name": "lookup_order", "arguments": {"orderId": order_id}})
        res = requests.post(
            MCP_URL,
            headers={"accept": "application/json, text/event-stream"},
            json={"jsonrpc": "2.0", "id": 1, **request},
        )
        return res.text


# Helix-held key (the default): HelixID signs when the agent asks.
signer = HelixCustodialSigner(
    AGENT_DID,
    api_url="https://api.helixid.dev",
    api_key=os.environ["HELIX_API_KEY"],  # this agent's API key
)

tools = [helix_id_crewai_tool(LookupOrder(), signer=signer, audience=SERVICE_DID)]

support_agent = Agent(
    role="Support agent",
    goal="Answer questions about orders",
    backstory="Handles order lookups for the support team.",
    tools=tools,
)
```

The service side: one gate in front of the MCP app.

```python
from helix_mcp_middleware import HelixMcpGate, LocalVerifierOptions

app = HelixMcpGate(
    mcp_app,  # the MCP Streamable HTTP app
    resource="https://orders.example.com/mcp",
    verifier=LocalVerifierOptions(service_did=SERVICE_DID),
    tool_scopes={"lookup_order": ["orders:read"]},
)
```

The gate verifies each request in the service's own process and refuses a call whose scopes do not cover the tool. See [`helix_mcp_middleware`](../sdk/sdk-py.md#helix_mcp_middleware).

## Acting for a user

Pass `chain` to carry the user's service visa with the agent's request:

```python
tool = helix_id_crewai_tool(
    LookupOrder(),
    signer=signer,
    audience=SERVICE_DID,
    chain=chain,  # the grant: the delegation chain, root to leaf
)
```

The service visa comes from the user's consent. A call to a tool that needs it, made without it, is answered `needs_authorization` with a link to the service's own consent page, which signs the user in and sends them on to Helix's consent page. See [Agents that are not yet authorized](./mcp.md#agents-that-are-not-yet-authorized) and [Who Issues What](../concepts/two-issuer-model.md#the-consent-flow).
