---
id: travel-concierge
title: "Demo B — LLM Agent with a Protected MCP Tool"
sidebar_label: "Demo B — Travel Concierge"
sidebar_position: 3
description: A real LLM agent signs each call to a protected MCP booking tool, plus scopes, revocation and agent-to-agent hand-offs.
---

# Demo B — LLM agent with a protected MCP tool

A real LLM travel agent has a HelixID passport (its DID) and calls a protected MCP booking tool. The booking runs only after the MCP server has verified, in its own process, the request proof the agent signed, and any service visa (a delegation link, `DelegationCredential`) the agent carries.

Each agent acts on its own base visas (capability attestations, `CapabilityAttestationCredential`): the scopes its card attests. A chain appears only when one agent hands work to another. This demo also covers **revocation** and **agent-to-agent delegation**.

## Step 1 — Get an LLM API key

The concierge uses a real LLM to decide when to call the booking tool. Obtain a key from Anthropic, OpenAI, Azure OpenAI, or Google AI Studio (Gemini):

- [Anthropic Console](https://console.anthropic.com/settings/keys)
- [OpenAI Platform](https://platform.openai.com/api-keys)

## Step 2 — Get the demo

```bash
git clone https://github.com/helixid/helixid.git
cd helixid/examples/e2e-travel-concierge
cp .env.example .env
```

Edit `.env` and add your provider and API key:

```bash
LLM_PROVIDER=anthropic # anthropic (default) | openai | azure | gemini
LLM_API_KEY=your-provider-key
```

`azure` also needs `AZURE_OPENAI_ENDPOINT` and `AZURE_OPENAI_DEPLOYMENT`. `LLM_MODEL` is an optional override that only the Gemini provider reads; the other providers use a fixed model. This demo's `docker-compose.yml` does not pass `LLM_MODEL` to the agent yet; the Python variant does.

## Step 3 — Run it

```bash
docker compose up --build
```

This starts the HelixID API with SQLite in `did:web` mode, the HelixID Console, a protected MCP server, the LLM agent, and the web chat. A one-shot `helixid-setup` service enrolls the service and the Concierge agent, prints `Seed complete`, and exits.

:::note[Each agent holds its own key]
In this demo every agent holds its own key. `helix init` generates it inside the demo and writes it, with the DID document and card, to the agent's own directory on the shared volume. HelixID only ever receives the public key. The agent signs its request proofs with it, and also the service visas it passes on and its own status list, which holds the revocation entries of those service visas.

The admin key is the operator's credential here: it creates agents and the service, and revokes. It never signs as an agent.
:::

:::note[Which database is the source of truth]
The HelixID database holds the real trust state: agents, their base visas, the copies of service visas, status lists, revocation and audit events. The Travel Concierge app's persona list is only local demo state used to show selectable agents in the chat UI. It holds no credential; a service visa lives in the agent service's memory and is made again after a restart.
:::

| URL | What |
| --- | --- |
| **http://localhost:8090** | Travel Concierge chat (no sign-in) |
| **http://localhost:8080** | HelixID Console — sign in `admin` / `admin`, then open **Audit** |
| http://localhost:7100 | The protected MCP server |
| http://localhost:4000 | The agent service (`/call-tool`, for calls without the LLM) |

A Python-agent variant, `e2e-travel-concierge-py`, runs the same flow on offset ports (chat 8091, Console 8082, MCP server 7101, agent 4001). See the [port table](./overview.md#where-each-demo-listens).

:::caution[This demo has no LLM fallback]
Unlike the [consent demo](./consent-demo.md), the concierge needs a working LLM and will surface the provider's error until it recovers. The free Google AI Studio tier returns `503 UNAVAILABLE` under load and rate-limits quickly — set `LLM_PROVIDER=anthropic` or `openai` for a steadier run.

To confirm the trust layer works with no LLM in the loop, use the [checks](#confirming-the-tool-is-actually-protected) below.
:::

## Step 4 — The four guided use cases

The web chat has four tabs, each exercising a different trust decision against the same MCP server and the same `search_flights` / `book_flight` tools. `search_flights` needs `read:catalog`; `book_flight` needs `write:orders`.

| Use case | Agent state | What to try | Expected result |
| --- | --- | --- | --- |
| **1 — Full-access agent** | Concierge holds base visas for `read:catalog` + `write:orders` and acts on them, with no chain | Book a flight | Booking succeeds |
| **2 — Read-only agent** | An agent onboarded at runtime holds a base visa for `read:catalog` only | Search, then book | Search succeeds; booking is refused (`INSUFFICIENT_SCOPE`) |
| **3 — Revoked agent** | Concierge is revoked through the live API (`POST /v1/agents/:did/revoke`) | Retry booking | Refused |
| **4 — Delegated agent** | Research carries a service visa Planner signed, allowing only `read:catalog` | Search, then book | Search through the service visa succeeds; booking is refused (`INSUFFICIENT_SCOPE`) |

### Use case 1 — Full-access agent

With **Concierge Agent** selected, type or click **Fill booking prompt**:

> **Book flight BA249 for Ada Lovelace**

The LLM calls `book_flight`. The selected agent signs a request proof with its own key. It carries no chain: the service allows what the agent's base visas allow, within the scopes the service offers. The MCP server verifies the proof and checks the `write:orders` scope before creating the booking, and its log shows `GRANTED book_flight` with the agent's DID and scopes. Refresh **Console → Audit** to see the agent's creation and enrollment.

### Use case 2 — Read-only agent

In the **Console**, create an agent that holds its own key and a base visa only for `read:catalog`, and copy its enrollment token. In the chat, **Open onboarding** takes that token and a display name. The agent service runs `helix init` with the token: it generates the agent's key and registers only the public key. The new agent appears in the selector within a few seconds — no restart.

Select the new agent and search (succeeds — it holds a base visa for `read:catalog`), then try to book (refused — it lacks `write:orders`). The difference is produced by the service's verifier, not by UI filtering: the booking tool is offered to both agents, and only their cards decide.

### Use case 3 — Revoked agent

Select **Concierge Agent**, run the booking from use case 1 once as a baseline, then open the tab and click **Revoke selected agent**. The agent service revokes the Concierge through the live admin API (`POST /v1/agents/:did/revoke`): all its base visas and the service visas it signed are revoked, and HelixID stops serving its DID document and card. The browser never sees a credential, a key or the admin key.

Retry the same booking: the Concierge still signs a fresh request proof, but the service refuses the call. Its DID document is gone, and its base visas read revoked on the live status list. This is the point of [status-list revocation](../concepts/revocation.md) — nothing was rotated.

Revoking is final for that run. Reset with `docker compose down -v` to start again with a fresh Concierge.

### Use case 4 — Delegated agent

Click **Create demo agents**. The agent service enrolls a **Planner Agent** and a **Research Agent**, both holding base visas for `read:catalog` + `write:orders`.

Click **Delegate read access**. Planner starts a hand-off in its SDK (`kyaos.handOff`): it signs, with its own key, a service visa to Research that allows only `read:catalog` and is valid for an hour. It signs its own status list, which holds the service visa's revocation entry, and hands HelixID a copy of the service visa. HelixID signs nothing. Research keeps the service visa in the agent service's memory; nothing is written to a file.

With **Research Agent** selected, search succeeds through the service visa, and booking is refused because the service visa does not allow `write:orders`. A call that carries a service visa is judged by it: Research acts for Planner, and gets what the service visa allows, within its own card and within what Planner holds. A service visa may allow what its parent allows or less, never more, and the verifier checks that at every service visa in the chain. See [Delegation & Service Visas](../concepts/delegation.md).

A hand-off of a scope Planner does not hold is refused at the service (`STARTING_AGENT_UNAUTHORIZED`), and the agent service refuses to ask for one (`SCOPE_ESCALATION_DENIED`). Revoking Planner ends what it handed on: the service refuses a chain whose starting agent is revoked.

## Confirming the tool is actually protected

Call a tool as an agent, without the LLM. The agent service signs the request proof exactly as the chat would:

```bash
curl -s localhost:4000/call-tool -H 'content-type: application/json' \
  -d '{"personaId":"concierge","toolName":"book_flight","input":{"flightId":"BA249","passengerName":"Ada Lovelace"}}'
```

Then call the MCP tool directly with no request proof at all:

```bash
curl -s http://localhost:7100/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"book_flight","arguments":{"flightId":"BA249","passengerName":"Mallory"}}}'
```

The tool result is an error: `Refused by HelixID [PROOF_MISSING]: no request proof was supplied.` The refusal comes from the service's verifier, not from the app.

For the Python variant, use ports 4001 and 7101.

## Reset

```bash
docker compose down -v
```

This wipes HelixID's SQLite state, the persona list and the keys.

Source: [`examples/e2e-travel-concierge`](https://github.com/helixid/helixid/tree/main/examples/e2e-travel-concierge). A Python-agent variant is in [`e2e-travel-concierge-py`](https://github.com/helixid/helixid/tree/main/examples/e2e-travel-concierge-py).
