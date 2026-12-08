---
id: consent-demo
title: "Demo A — User Consent Across Two Services"
sidebar_label: "Demo A — Consent"
sidebar_position: 2
description: A travel agent books a flight and a hotel from two independent service providers, each asking the user's consent once.
---

# Demo A — user consent across two services

This is [the consent flow](../concepts/two-issuer-model.md#the-consent-flow) running. A travel agent books a flight and a hotel from **two independent service providers**, each with its own `did:web` identity and its own key.

The point of the demo is one assertion: **the second booking with the same service provider does not ask the user again.**

No LLM API key required — the agent falls back to a **scripted planner** if you don't set one, and the chat header switches to `Scripted planner` to show it has. That fallback also catches a rate-limited or unavailable provider mid-run, so this demo keeps working when the concierge demo can't. To use an LLM instead, set `LLM_PROVIDER` to `gemini`, `openai` or `anthropic` and `LLM_API_KEY` in `.env`.

```bash
git clone https://github.com/helixid/helixid.git
cd helixid/examples/e2e-consent-demo
cp .env.example .env
docker compose up --build
```

| URL | What |
| --- | --- |
| **http://localhost:4100** | Travel Planner chat — sign in `traveler` / `demo123` |
| **http://localhost:8080** | HelixID Console — sign in `admin` / `admin`, then open **Audit** |
| http://localhost:4101 | Airline SP (Helix Air) |
| http://localhost:4102 | Hotel SP (Helix Stay) |

A Python-agent variant, `e2e-consent-demo-py`, runs the same flow on offset ports (chat 4200, Console 8081) so it can run alongside this one. See the [port table](./overview.md#where-each-demo-listens).

:::warning[Allow popups for localhost]
The agent opens the consent page in a **popup** and waits for the decision there. The demo needs popups allowed for `localhost`, and the chat tab left open — otherwise the flow stalls at step 3.
:::

## What to watch, in order

| Step | What happens | Why it matters |
| --- | --- | --- |
| 1 | Search for a flight | **No consent prompt** — search is open and needs no scope |
| 2 | Try to book it | The airline answers `needs_authorization`: the agent has a DID and signed its request, but carries no grant from this user |
| 3 | Approve on the consent page | The approval becomes the root hop of the agent's grant at the airline |
| 4 | Booking completes | The agent retries and carries the grant. The airline verifies the request proof and the grant in its own process |
| 5 | Book a hotel | A **different** SP, so it asks again — nothing the airline's grant says carries over |
| 6 | Book a return flight | **No prompt this time** — the agent carries the grant it already holds |

Steps 5 and 6 together are the per-service rule made visible: a grant names one service, and once the agent holds it, repeat calls to that same service skip consent entirely.

Step 2 is the other half. The airline does not decide for the user: it sends the agent to the **user**, because consent is the user's to give.

## How consent works here

- **Every call is signed by the agent** with a request proof and, once the user has consented at that SP, carries the grant. Each SP verifies both in-process with `@helixid/mcp-middleware`: the DIDs, the agent's card, status lists, each proof once. There is no call to HelixID per request.
- **A call without the user's authority** gets the SP's `needs_authorization` answer. Its consent link points at HelixID's consent page.
- **On the consent page** the user approves, and the root hop of the agent's grant is signed with a key that belongs to that user at that SP.
- **Consent never widens what the agent may do.** The SP's verifier intersects the grant with the agent's attestations again on every call.

In this demo the agent and both SPs hold their own keys; HelixID hosts their `did:web` documents.

## The audit trail

Open **Console → Audit** for the agents' creation and the grants.

Each service provider logs its own decisions — the open tool, the consent challenge, the authorization, the action and its result — as JSON lines on stdout. The SP reports them itself: recording them from the agent would mean trusting the agent's account of its own authorization.

A refusal is recorded just as clearly as an approval — that's the point. An audit trail that only shows successes cannot answer "did anything try and fail?"

## The regression test

Step 6 is covered by an automated test that asserts on prompt **counts**, not just "the booking worked":

```bash
pnpm --filter @helixid/example-e2e-consent-demo test
```

Run it from the repository root after `pnpm install`. The test starts a real API in process, both SP servers and the agent, and plays the user on the consent page. No LLM is involved.

Counting prompts is the only way to catch a grant silently failing to apply — the booking would still succeed, just with an extra consent screen nobody noticed.

## Reset

```bash
docker compose down -v
```

Source and full walkthrough: [`examples/e2e-consent-demo`](https://github.com/helixid/helixid/tree/main/examples/e2e-consent-demo). A Python-agent variant of the same demo is in [`e2e-consent-demo-py`](https://github.com/helixid/helixid/tree/main/examples/e2e-consent-demo-py).
