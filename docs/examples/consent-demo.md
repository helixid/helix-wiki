---
id: consent-demo
title: "Demo A — User Consent Across Two Services"
sidebar_label: "Demo A — Consent"
sidebar_position: 2
description: A travel agent books a flight and a hotel from two independent service providers, each asking the user's consent once on HelixID's consent page.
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
| http://localhost:3000 | HelixID API, and its consent page |

Each SP has its own demo users. You sign in to an SP only when it asks for consent:

| SP | Sign in with |
| --- | --- |
| Helix Air | `ada` / `air-demo-ada`, or `grace` / `air-demo-grace` |
| Helix Stay | `ada` / `stay-demo-ada`, or `grace` / `stay-demo-grace` |

A Python-agent variant, `e2e-consent-demo-py`, runs the same flow on offset ports (chat 4200, Console 8081, API 3001) so it can run alongside this one. See the [port table](./overview.md#where-each-demo-listens).

:::warning[Allow popups for localhost]
The agent opens the SP's sign-in, and then HelixID's consent page, in a **popup** and waits for the decision there. The demo needs popups allowed for `localhost`, and the chat tab left open — otherwise the flow stalls at step 3.
:::

## What to watch, in order

| Step | What happens | Why it matters |
| --- | --- | --- |
| 1 | Search for a flight, for example TVM to Delhi on a date | **No consent prompt** — `search_flights` is open and needs no scope |
| 2 | Try to book it | The airline answers with its signed `needs_authorization` challenge: the agent has a passport (its DID) and signed its request, but carries no service visa (a grant, `DelegationCredential`) from this user. The chat shows a consent card |
| 3 | Click **Review permissions**, sign in to Helix Air, and approve on HelixID's consent page | Helix Air signs you in, then sends you to HelixID's page. You pick how long to allow the agent, and your own key at Helix Air signs one service visa for it |
| 4 | Booking completes | The agent was waiting for your decision. It sends the call again, carrying the service visa. The airline verifies the request proof and the service visa in its own process |
| 5 | Book a hotel | A **different** SP, so it asks again, after you sign in to Helix Stay. A different key of yours signs it — nothing the airline's service visa says carries over |
| 6 | Book a return flight | **No prompt this time** — the agent carries the service visa it already holds |

Steps 5 and 6 together are the per-service rule made visible: a service visa names one service, and once the agent holds it, repeat calls to that same service skip consent entirely.

Step 2 is the other half. The airline does not decide for the user: it sends the agent to the **user**, because consent is the user's to give.

The right-hand rail of the chat shows, for each SP, the scopes you consented to, how long the service visa lasts, and your key at that SP.

## How consent works here

- **Every call is signed by the agent** with a request proof and, once the user has consented at that SP, carries the service visa. Each SP verifies both in-process with `@helixid/mcp-middleware`'s local verifier: the DIDs, the agent's card, status lists read live, attenuation, each proof once. There is no call to HelixID per request.
- **A call without the user's authority** gets the SP's signed `needs_authorization` challenge. Its link is the SP's own `/consent` page (`createServiceLoginConsent`). The agent checks the SP's signature, and that the HelixID the challenge names is the SP's own, before it shows the link.
- **The SP signs its user in.** The agent never tells the SP who the user is. After the user signs in, the SP creates the consent request at HelixID for that user, signs a short-lived, single-use pass for it, and redirects to HelixID's consent page. HelixID runs no sign-in of its own and opens the page only with that pass.
- **On the consent page** the user picks how long to allow the agent: just this once (5 minutes), 1 hour, 1 day, 7 days, 30 days, or until the SP's limit, never longer than the SP allows. In this demo the SP's limit is `CONSENT_WINDOW_SECONDS`, 30 days by default. The user may also untick scopes. Then the user's pairwise `did:key` for that SP signs **one service visa** for the agent.
- **A service visa is never renewed.** When it ends, or the user withdraws it, the user is asked again.
- **The agent runs the loop with one SDK call**, `kyaos.consent.callWithConsent`. While the user signs in and decides, it waits for the decision through the SP's HelixID, so a decline shows at once. Service visas are kept in memory per user and SP; nothing is written to a file. After a restart, the SP answers a new challenge with the service visa the user already gave, so the user is not asked to approve again.
- **Consent never widens what the agent may do.** The consent page offers only those scopes the SP offers for which the agent holds a base visa (a capability attestation, `CapabilityAttestationCredential`), and the SP's verifier intersects the service visa with the agent's base visas again on every call.

In this demo the agent and both SPs hold their own keys; HelixID hosts their `did:web` documents. The user's pairwise keys are held by HelixID.

## The audit trail

Open **Console → Audit** for the agent's creation and each consent request and decision.

Each service provider logs its own decisions — the open tool, the consent challenge, the authorization, the action and its result — as JSON lines on stdout. The SP reports them itself: recording them from the agent would mean trusting the agent's account of its own authorization.

A refusal is recorded just as clearly as an approval — that's the point. An audit trail that only shows successes cannot answer "did anything try and fail?"

## The regression test

Step 6 is covered by an automated test that asserts on challenge **counts**, not just "the booking worked":

```bash
pnpm --filter @helixid/example-e2e-consent-demo test
```

Run it from the repository root after `pnpm install`. The test starts a real API in process, both SP servers and an agent that holds its own key, and plays the user: it signs in at the SP, then answers on HelixID's consent page. No LLM is involved. It also checks that a decline books nothing, that the airline's service visa is no authority at the hotel, and that a call signed for the airline is refused by the hotel.

Counting challenges is the only way to catch a service visa silently failing to apply — the booking would still succeed, just with an extra consent screen nobody noticed.

## Running it without Docker

Start the HelixID API at the repository root (`pnpm dev`, with `DID_METHOD=web` and `DID_DOMAIN=localhost:3000`), then in `examples/e2e-consent-demo`:

```bash
export HELIX_API_URL=http://localhost:3000 HELIX_ADMIN_API_KEY=<the API's admin key>
pnpm run setup          # enrolls both SPs and the agent, once
pnpm run sp:airline     # :4101
pnpm run sp:hotel       # :4102
pnpm run agent          # :4100
```

The agent reads `HELIX_AGENT_DID` and `HELIX_SIGNING_KEY` from the `signing-key.env` that `helix init` wrote in `.data/wallets/travel-planner/`.

## Reset

```bash
docker compose down -v
```

Source and full walkthrough: [`examples/e2e-consent-demo`](https://github.com/helixid/helixid/tree/main/examples/e2e-consent-demo). A Python-agent variant of the same demo is in [`e2e-consent-demo-py`](https://github.com/helixid/helixid/tree/main/examples/e2e-consent-demo-py).
