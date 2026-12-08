---
id: overview
title: Examples
sidebar_label: Overview
sidebar_position: 1
description: Four Docker demos you run with one command, plus short scripts you run against a local API.
---

# Examples

There are two kinds of example, and they have very different setup costs.

- **[Full demos](#full-demos-docker)** — Docker, one command, self-contained. Start here.
- **[Scripts](#scripts-local-api)** — short scripts against a local API, for reading the signing and verification path in code.

Everything lives in [`examples/`](https://github.com/helixid/helixid/tree/main/examples) in the [`helixid`](https://github.com/helixid/helixid) repository.

## Full demos (Docker)

Each demo is self-contained. You need **this repo and Docker** — no second checkout, no pre-built sibling packages, no registry credentials.

```bash
git clone https://github.com/helixid/helixid.git
cd helixid/examples/<demo>
cp .env.example .env     # set LLM_API_KEY if the demo needs one
docker compose up --build
```

| Demo | Language | What it proves | LLM key |
| --- | --- | --- | --- |
| [`e2e-consent-demo`](./consent-demo.md) | TypeScript | Two independent service providers each ask the user's consent on HelixID's consent page, where the user picks how long to allow and their own key signs one service visa (a grant, `DelegationCredential`); a second booking with the same provider reuses the service visa instead of asking again | optional |
| `e2e-consent-demo-py` | Python | The same flow through `helixid-sdk-py` | optional |
| [`e2e-travel-concierge`](./travel-concierge.md) | TypeScript | An LLM agent signs a request proof per call; the MCP service verifies it in-process before a tool runs, on the agent's own base visas (capability attestations, `CapabilityAttestationCredential`) or on a service visa another agent signed | **required** |
| `e2e-travel-concierge-py` | Python | The same flow through `helixid-sdk-py` | **required** |

New here? Run **[the consent demo](./consent-demo.md)** — it needs no API key and shows the whole identity → consent → verification → action → audit story end to end.

### How the demos are wired

Every demo builds `helix-api` from the repository's own root `Dockerfile`, so you run the code you just cloned, and builds its demo services from its `docker/` directory. `e2e-travel-concierge-py` reuses the TypeScript demo's seeder and chat UI rather than duplicating them.

The **Console is the exception** — it is *pulled* from Docker Hub as `helixid/console` rather than built. It lives in [its own repo](https://github.com/helixid/helix-console) and publishes a multi-arch image, so running a demo never requires cloning it. Each demo's `docker/console.Dockerfile` is two lines: `FROM helixid/console:latest` plus its own nginx server block, which same-origin-proxies `/v1` to `helix-api` because the demo API ships without CORS.

SDK packages resolve as ordinary dependencies during the image build — `@helixid/sdk-js` and `@helixid/mcp-middleware` from npm, and `helixid-sdk-py` from PyPI. Nothing is vendored from a sibling directory.

The agents and services in the demos hold their own keys: each key is generated inside the demo (for an agent, by `helix init`) and never leaves it. HelixID hosts their `did:web` documents and only ever sees the public keys. The open-source server supports only this: it refuses `keyCustody: 'helix'`.

:::note[On the hosted service the default is different]
On the hosted service (`api.helixid.dev`) a new agent gets a Helix-held key by default, and HelixID signs for it when the agent asks. An agent can still hold its own key there. See [Choosing key custody](../get-started/installation-and-modes.md#choosing-key-custody).
:::

### Where each demo listens

:::warning[Run one demo at a time]
The two TypeScript demos both publish `3000` and `8080`, so they collide with each other. The Python ports are offset, so a Python demo *can* run alongside its TypeScript twin.
:::

| | `e2e-consent-demo` | `e2e-consent-demo-py` | `e2e-travel-concierge` | `e2e-travel-concierge-py` |
| --- | --- | --- | --- | --- |
| **Main UI** | **4100** (chat) | **4200** (chat) | **8090** (chat) | **8091** (chat) |
| **Console** | **8080** | **8081** | **8080** | **8082** |
| HelixID API | 3000 | 3001 | 3000 | 3002 |
| Airline SP | 4101 | 4201 | — | — |
| Hotel SP | 4102 | 4202 | — | — |
| MCP server | — | — | 7100 | 7101 |
| Agent API (`/call-tool`) | — | — | 4000 | 4001 |

### Signing in

Every sign-in across the demos uses a fixed demo credential:

| Where | Sign in with |
| --- | --- |
| Travel Planner chat (consent demos) | `traveler` / `demo123` |
| Helix Air sign-in (consent demos) | `ada` / `air-demo-ada`, or `grace` / `air-demo-grace` |
| Helix Stay sign-in (consent demos) | `ada` / `stay-demo-ada`, or `grace` / `stay-demo-grace` |
| HelixID Console | `admin` / `admin` |

The Travel Concierge chat has no sign-in. HelixID's consent page has no sign-in of its own either: each service provider signs its user in, then sends them on to HelixID's page.

### When a demo doesn't behave

**"Gemini is temporarily unavailable" or rate-limited.** Nothing is wrong with your setup — the free Google AI Studio tier returns `503 UNAVAILABLE` under load and rate-limits quickly. The **consent demos fall back to a scripted planner** and keep working; the chat header switches to `Scripted planner`. The **travel-concierge demos have no fallback** and surface the error until the provider recovers. Set `LLM_PROVIDER=anthropic` or `openai` in `.env` for a steadier run.

**A booking is refused as revoked after a long pause.** An agent that holds its own key signs its own status list, which holds the revocation entries of the service visas it passes on. The list lapses after the API's status-list lifetime unless the agent signs it again. The demos sign it again before each call, but a stack left running for days may still hold stale state. Reset it:

```bash
docker compose down -v && docker compose up --build
```

`down -v` is the right reset any time a demo's state looks wrong; all demo state lives in those volumes.

**The consent popup never opens.** The agent opens the service provider's sign-in, and then HelixID's consent page, in a popup and waits for the decision there. The demo needs popups allowed for `localhost`, and the chat tab left open.

**The concierge chat shows a provider error.** The travel-concierge demos need a working LLM. To check that the trust layer works with no LLM in the loop, call the protected tool with no request proof. See [Confirming the tool is actually protected](./travel-concierge.md#confirming-the-tool-is-actually-protected).

**The build fails partway through an install**, with a socket or TLS error. The image build downloads the SDK packages and their dependencies from npm or PyPI, and a flaky connection fails it. Re-run `docker compose up --build` — it resumes from cached layers.

## Scripts (local API)

These run against an API you start yourself, rather than in Docker.

```bash
git clone https://github.com/helixid/helixid.git
cd helixid
nvm use            # Node version pinned in .nvmrc
pnpm install
```

Configure `.env` from `.env.example` — the SQLite path needs no external infrastructure — and set `HELIX_ADMIN_API_KEY`. Keep `DID_METHOD=web` and `DID_DOMAIN=localhost:3000`, and do not set `NODE_ENV=production`: outside production the API reads DID documents and status lists over http on loopback, which the scripts need. Then start the server:

```bash
set -a; source .env; set +a
pnpm dev
```

:::tip[If the server won't start]
A first run can fail with `SyntaxError: The requested module '@prisma/client' does not provide an export named 'PrismaClient'`. Generate the Prisma client and start again:

```bash
pnpm db:generate
pnpm dev
```
:::

With the server running, in another terminal with the same environment exported:

```bash
pnpm example:request-proof
pnpm example:self-verify
pnpm example:revocation-check
pnpm example:delegation-demo
```

None needs an LLM or Docker. Each one creates a service and agents that hold their own keys. One agent hands work to another with a service visa it signs itself, and the calling agent signs a request proof for every tool call. What each one does: [Example Scripts](./local-verification.md) and [Delegation Chain](./delegation-chain.md).

### Framework middleware

`examples/framework-middleware` exercises the real LangChain and MCP adapters against the live API, with no mocked client: an agent with its own key, a request proof on every MCP request, and a service that verifies it in-process with `helixidMCPMiddleware` and `createLocalVerifier`. The agent carries no chain: it calls on its own base visas, which the service accepts by default for the scopes it offers.

Set `HELIX_ADMIN_API_KEY` in `.env`, start the server, then:

```bash
pnpm example:middleware:setup
pnpm example:middleware:langchain
pnpm example:middleware:mcp
```

| Script | What it shows |
| --- | --- |
| `example:middleware:setup` | Registers a service (`POST /v1/services`), creates an agent that holds its own key (`POST /v1/agents`) with base visas for `read:orders` and `read:catalog`, and runs `helix init` for it. Run it once |
| `example:middleware:langchain` | `HelixIDToolWrapper` wraps an orders tool; the tool signs the MCP request it sends with `signCurrentRequest`, and the orders server's middleware verifies it. A second tool asking for `write:inventory`, which the agent has no base visa for, is refused |
| `example:middleware:mcp` | `kyaos.withRequestProof` signs `tools/call` requests: allowed for `read:orders`, the same request sent again refused (`nonce_replayed`), and `write:inventory` refused for a missing scope |

The setup script writes the agent's files (`did.json`, `card.json`, `signing-key.env`) and `agent.json`, which records the agent's DID, key id and service, to `examples/framework-middleware/agent/`. That directory is ignored by Git. The admin key is needed for setup only: it never signs as the agent.

## Running the Console on its own

The demos bring their own Console. To run it against your own API instead, run the `helixid/console` image or clone [`helix-console`](https://github.com/helixid/helix-console) — see [Operator Console](../self-hosting/console.md).
