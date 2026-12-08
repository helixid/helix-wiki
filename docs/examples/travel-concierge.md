---
id: travel-concierge
title: "Demo B — LLM Agent with a Protected MCP Tool"
sidebar_label: "Demo B — Travel Concierge"
sidebar_position: 3
description: A real LLM agent signs each call to a protected MCP booking tool — plus scopes, revocation and delegation.
---

# Demo B — LLM agent with a protected MCP tool

A real LLM travel agent has a HelixID identity and calls a protected MCP booking tool. The booking runs only after the MCP server has verified, in its own process, the request proof the agent signed and the grant it carries.

This demo also covers **revocation** and **agent-to-agent delegation**.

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

`azure` also needs `AZURE_OPENAI_ENDPOINT` and `AZURE_OPENAI_DEPLOYMENT`. `LLM_MODEL` is an optional override that only the Gemini provider reads.

## Step 3 — Run it

```bash
docker compose up --build
```

This starts the HelixID API with SQLite in `did:web` mode, the HelixID Console, a protected MCP server, the LLM agent, and the web chat. A one-shot `helixid-setup` service enrolls the service and the Concierge agent, prints `Seed complete`, and exits.

:::note[Each agent holds its own key]
In this demo every agent holds its own key. `helix init` generates it inside the demo and writes it, with the DID document and card, to the agent's own directory on the shared volume. HelixID only ever receives the public key. The agent signs its request proofs with it.

The admin key is the operator's credential here: it creates agents and the service, issues grants and revokes. It never signs as an agent.
:::

:::note[Which database is the source of truth]
The HelixID database holds the real trust state: agents, their credentials and attestations, grants, status lists, revocation and audit events. The Travel Concierge app's persona list is only local demo state used to show selectable agents in the chat UI.
:::

| URL | What |
| --- | --- |
| **http://localhost:8090** | Travel Concierge chat — sign in `traveler` / `demo123` |
| **http://localhost:8080** | HelixID Console — sign in `admin` / `admin`, then open **Audit** |
| http://localhost:7100 | The protected MCP server |

A Python-agent variant, `e2e-travel-concierge-py`, runs the same flow on offset ports (chat 8091, Console 8082). See the [port table](./overview.md#where-each-demo-listens).

:::caution[This demo has no LLM fallback]
Unlike the [consent demo](./consent-demo.md), the concierge needs a working LLM and will surface the provider's error until it recovers. The free Google AI Studio tier returns `503 UNAVAILABLE` under load and rate-limits quickly — set `LLM_PROVIDER=anthropic` or `openai` for a steadier run.

To confirm the trust layer works with no LLM in the loop, use the [denial check](#confirming-the-tool-is-actually-protected) below.
:::

## Step 4 — The four guided use cases

The web chat has four tabs, each exercising a different trust decision against the same MCP server and the same `search_flights` / `book_flight` tools:

| Use case | Agent state | What to try | Expected result |
| --- | --- | --- | --- |
| **1 — Full-access agent** | Concierge is attested for `read:catalog` + `write:orders`, and its grant allows both | Book a flight | Booking succeeds |
| **2 — Read-only agent** | An agent onboarded at runtime is attested for `read:catalog` only | Search, then book | Search succeeds; booking is refused (`INSUFFICIENT_SCOPE`) |
| **3 — Revoked agent** | Concierge's identity credential and the root hop of its grant are revoked through the live API | Retry booking | Refused (`STATUS_REVOKED`) |
| **4 — Delegated agent** | Research has no grant of its own, then carries a hop Planner signed allowing `read:catalog` | Search, then book | Delegated search succeeds; booking is refused (`INSUFFICIENT_SCOPE`) |

### Use case 1 — Full-access agent

With **Concierge Agent** selected, type or click a suggestion:

> **Book flight BA249 for Ada Lovelace**

The LLM calls `book_flight`. The selected agent signs a request proof with its own key and the call carries its grant. The MCP server verifies both and checks the `write:orders` scope before creating the booking. Refresh **Console → Audit** to see the agent's creation and the grant.

### Use case 2 — Read-only agent

In the **Console**, create an agent that holds its own key and is attested only for `read:catalog`, and copy its enrollment token. In the chat, **Open onboarding** takes that token and a display name. The agent service runs `helix init` with the token: it generates the agent's key and registers only the public key. The new agent appears in the selector — no restart.

Select the new agent and search (succeeds — it is attested for `read:catalog`), then try to book (refused — it lacks `write:orders`). The difference is produced by the service's verifier, not by UI filtering: the booking tool is offered to both agents, and only their credentials and grants decide.

### Use case 3 — Revoked agent

Select **Concierge Agent**, open the tab, and click **Revoke selected agent**. The agent service revokes, through the live API, the Concierge's identity credential (`POST /v1/vcs/:vcId/revoke`) and the root hop of its grant (`DELETE /v1/grants/:id`, which takes every hop below it). The browser never sees a credential, a key or the admin key.

Retry the same booking: the Concierge still signs a fresh request proof, but the service reads the revoked bits from the live status lists and refuses the call. This is the point of [status-list revocation](../concepts/revocation.md) — nothing was rotated.

Reset with `docker compose down -v` to start again with a fresh Concierge.

### Use case 4 — Delegated agent

Click **Create demo agents**. The agent service enrolls a Planner Agent, whose grant allows `read:catalog` + `write:orders`, and a Research Agent with no grant of its own. Research can neither search nor book.

Click **Delegate read access**. Planner signs, with its own key, a hop to Research under its grant, allowing only `read:catalog`. Research now carries the chain root → Planner → Research.

Research can now search through the delegated hop, but booking is refused because the hop does not allow `write:orders` — a hop may allow what its parent allows or less, never more, and the verifier checks that at every link. See [Delegation & Grants](../concepts/delegation.md).

## Confirming the tool is actually protected

Call the MCP tool with no request proof at all:

```bash
curl -s http://localhost:7100/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"book_flight","arguments":{"flightId":"BA249","passengerName":"Mallory"}}}'
```

The tool result is an error: `Refused by HelixID [PROOF_MISSING]: no request proof was supplied.`

## Reset

```bash
docker compose down -v
```

Source: [`examples/e2e-travel-concierge`](https://github.com/helixid/helixid/tree/main/examples/e2e-travel-concierge). A Python-agent variant is in [`e2e-travel-concierge-py`](https://github.com/helixid/helixid/tree/main/examples/e2e-travel-concierge-py).
