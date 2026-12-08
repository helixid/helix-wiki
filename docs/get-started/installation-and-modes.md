---
id: installation-and-modes
title: Installation & Modes
sidebar_label: Installation & Modes
sidebar_position: 3
description: Install the SDK, choose how an agent's key is held, run the server, and create an agent.
---

# Installation & Modes

## Install

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```bash
npm install @helixid/sdk-js
```

Framework adapters and operator tooling are separate packages:

```bash
npm install @helixid/mcp-middleware  # protect an MCP server's tools
npm install @helixid/langchain       # LangChain / LangGraph tool wrapper
npm install -g @helixid/cli          # operator CLI (`helix`)
npm install -g @helixid/mcp-server   # operator tools over MCP (`helix-mcp-server`)
npm install @helixid/did-hedera      # optional Hedera DID support
```

`@helixid/mcp` is the old combined package and is no longer updated; use `@helixid/mcp-middleware`.

The SDK and its adapters live in [`helix-sdk-js`](https://github.com/helixid/helix-sdk-js), a pnpm workspace. To build from source:

```bash
pnpm install
pnpm build
```

</TabItem>
<TabItem value="py" label="Python">

```bash
pip install helixid-sdk-py
```

Framework adapters are extras on the same package, not separate installs:

```bash
pip install "helixid-sdk-py[langchain]"       # LangChain integration
pip install "helixid-sdk-py[crewai]"          # CrewAI integration
pip install "helixid-sdk-py[mcp-middleware]"  # MCP auth middleware
pip install "helixid-sdk-py[all]"             # everything above
```

The core package needs Python 3.9 or later; the framework extras need 3.10 or later. There is no Python CLI — the `helix` CLI is deliberately not duplicated per language. The full reference is [Python SDK](../sdk/sdk-py.md).

The SDK lives in [`helix-sdk-py`](https://github.com/helixid/helix-sdk-py). To build from source:

```bash
pip install -e ".[dev,all]"
```

</TabItem>
</Tabs>

## Choosing key custody

Every agent has a DID and an Ed25519 key. You choose where the private key lives. Both choices are supported, and application code is the same in both: only the line that builds the signer differs.

| | Helix-held key (default) | Own key |
| --- | --- | --- |
| Who holds the private key | HelixID | The agent |
| How the agent signs | It asks HelixID: `POST /v1/agents/{did}/sign` | Locally, in its own process |
| Signer in the SDK | `HelixCustodialSigner` | `EnvSigner` |
| DID document and Entity Card | Served by HelixID | Served by HelixID, or by you on your own domain |
| Set-up | Create the agent. Nothing to install on the agent's host. | Run `helix init` on the agent's host |

A new account uses the **Helix-held key with Helix hosting** by default.

### Helix-held key (default)

Create the agent in the console at [app.helixid.dev](https://app.helixid.dev) or through the API. HelixID generates the key, keeps it, and serves the agent's DID document and Entity Card (`card.json`). The agent signs through `HelixCustodialSigner`, which calls `POST /v1/agents/{did}/sign`.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { HelixCustodialSigner } from '@helixid/sdk-js'

const signer = new HelixCustodialSigner({
  apiUrl: 'https://api.helixid.dev',
  did: process.env.AGENT_DID!,
  apiKey: process.env.HELIX_API_KEY!, // this agent's API key
})
```

</TabItem>
<TabItem value="py" label="Python">

```python
import os
from helix_sdk import HelixCustodialSigner

signer = HelixCustodialSigner(
    os.environ["AGENT_DID"],
    api_url="https://api.helixid.dev",
    api_key=os.environ["HELIX_API_KEY"],  # this agent's API key
)
```

</TabItem>
</Tabs>

An API key is tied to one agent or one service. An agent's key can only sign for that agent. Against a self-hosted server, pass the admin key instead (`adminApiKey` / `admin_api_key`).

### Own key

The agent holds its private key. HelixID only ever sees the public key.

Create the agent with the own-key choice and take the enrollment token you are given. Then, on the agent's host:

```bash
npm install -g @helixid/cli
helix init --token <enrollment-token> --out ./agent
```

`helix init` generates the key on that host and registers only the public key. It writes `did.json`, `card.json`, `signing-key.env` (the private key) and `helix-agent.json` to `./agent`. The agent then signs with `EnvSigner`, which reads the key from `HELIX_SIGNING_KEY` at each signature:

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { kyaos } from '@helixid/sdk-js'

const signer = new kyaos.EnvSigner({ did: process.env.AGENT_DID! })
```

</TabItem>
<TabItem value="py" label="Python">

```python
import os
from helix_sdk import kyaos

signer = kyaos.EnvSigner(os.environ["AGENT_DID"])
```

</TabItem>
</Tabs>

With Helix hosting the agent is active as soon as `helix init` finishes. To host the DID document and card on your own domain instead, publish `did.json` and `card.json` there, then run:

```bash
helix activate --token <enrollment-token> --out ./agent
```

HelixID reads the two documents from your domain and activates the agent only when they list the key you registered.

## DIDs

Agents, services and accounts are identified by `did:web` DIDs of this shape:

```
did:web:<domain>[:<kind>]:<random hex>
```

`<kind>` is `accounts`, `agents` or `services`. On the hosted service the domain is `api.helixid.dev`. A self-hosted server uses the domain it is served from: set `DID_METHOD=web` and `DID_DOMAIN`. See [DIDs & Identity](../concepts/dids-and-identity.md).

## Running the server

The smallest setup needs **no external infrastructure** beyond the API process itself: SQLite storage, in-memory cache, and `did:web`.

Create or update `.env`:

```bash
NODE_ENV=development
API_BASE_URL=http://localhost:3000

HELIX_STORAGE_ADAPTER=sqlite
HELIX_SQLITE_PATH=./data/helixid.sqlite
HELIX_CACHE_ADAPTER=memory

DID_METHOD=web
DID_DOMAIN=localhost:3000

HELIX_ADMIN_API_KEY=dev-admin-key-change-in-production   # at least 16 characters
HELIX_SIGNING_KEY=<32-byte-ed25519-private-key-hex>
HELIX_KEY_STORE_KEK=<64 hex characters: encrypts the keys HelixID holds for agents and services>
```

Start the API:

```bash
set -a; source .env; set +a
pnpm dev
```

Set `HELIX_KEY_STORE_KEK` for anything you intend to restart: without it the server uses a random key for the life of the process, and the keys it holds become unreadable afterwards. The full variable list, including Postgres and Redis, is in [Environment & Configuration](../self-hosting/configuration.md).

SQLite mode does not require running database migrations.

### Troubleshooting (SQLite users)

If startup fails with `SyntaxError: The requested module '@prisma/client' does not provide an export named 'PrismaClient'`, it is usually an install/generation/runtime issue — not a SQLite requirement issue.

Regenerate the Prisma client:

```bash
pnpm install
pnpm db:generate
pnpm dev
```

If needed, force a clean reinstall:

```bash
rm -rf node_modules
pnpm install --force
pnpm db:generate
pnpm dev
```

## Calling a service

The agent signs a proof for each request and puts it in the MCP request's `_meta`. The service verifies it in its own process.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { kyaos } from '@helixid/sdk-js';

const request = await kyaos.withRequestProof(
  { name: 'lookup_order', arguments: { orderId: 'ORD-1001' } },
  signer,                                       // either signer from above
  { audience: 'did:web:orders.example.com' },   // the DID of the service being called
);
// POST { jsonrpc: '2.0', id, ...request } to the service's /mcp
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_sdk import kyaos

request = kyaos.with_request_proof(
    {"name": "lookup_order", "arguments": {"orderId": "ORD-1001"}},
    signer,                                   # either signer from above
    audience="did:web:orders.example.com",    # the DID of the service being called
)
# POST {"jsonrpc": "2.0", "id": ..., **request} to the service's /mcp
```

</TabItem>
</Tabs>

`audience` must be the service's DID. The proof is bound to that service and to this one request body, carries a nonce, and lives 60 seconds at most.

On the service side, one gate verifies every call: `helixMcpGate` in TypeScript, `HelixMcpGate` in Python. See [MCP Integration](../integrations/mcp.md).

## Acting for a user

An agent can call a service on its own credentials, with no grant. A tool that needs a user's consent refuses such a call and answers `needs_authorization` with a consent link. The user approves, and the agent retries with the resume token it was given. Later calls carry the grant as `chain`:

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
const request = await kyaos.withRequestProof(call, signer, {
  audience: 'did:web:orders.example.com',
  chain, // the grant: the delegation chain, root to leaf
});
```

</TabItem>
<TabItem value="py" label="Python">

```python
request = kyaos.with_request_proof(
    call,
    signer,
    audience="did:web:orders.example.com",
    chain=chain,  # the grant: the delegation chain, root to leaf
)
```

</TabItem>
</Tabs>

See [Delegation & Grants](../concepts/delegation.md) for how grants are issued, narrowed and revoked.
