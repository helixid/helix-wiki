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
npm install -g @helixid/cli          # the `helix` CLI: init, custody take, operator workflows
npm install -g @helixid/mcp-server   # operator tools over MCP (`helix-mcp-server`)
npm install @helixid/did-hedera      # optional Hedera DID support
```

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

Framework adapters and stores are extras on the same package, not separate installs:

```bash
pip install "helixid-sdk-py[mcp-middleware]"  # MCP auth middleware (also needed by helix_transport)
pip install "helixid-sdk-py[langchain]"       # LangChain integration
pip install "helixid-sdk-py[crewai]"          # CrewAI integration
pip install "helixid-sdk-py[redis]"           # Redis replay store (KYAOS_NONCE_STORE=redis)
pip install "helixid-sdk-py[dynamo]"          # DynamoDB replay store (KYAOS_NONCE_STORE=dynamo)
pip install "helixid-sdk-py[all]"             # everything above
```

The core package needs Python 3.9 or later. The `mcp-middleware`, `langchain` and `crewai` extras need 3.10 or later.

The package also installs a `helix` command with the custody subcommands: `helix init` and `helix custody take`. They work like the same commands in `@helixid/cli`. The operator workflows (DIDs, wallets, status lists, VCs) are only in the JavaScript CLI. The full reference is [Python SDK](../sdk/sdk-py.md).

The SDK lives in [`helix-sdk-py`](https://github.com/helixid/helix-sdk-py). To build from source:

```bash
pip install -e ".[dev,all]"
```

</TabItem>
</Tabs>

## Choosing key custody

Every agent has a passport (its DID) and an Ed25519 key. You make two separate choices: where the private key lives (key custody), and who serves the DID document and Entity Card (DID hosting). Any combination is allowed. Application code is the same in every case: only the line that builds the signer differs.

Key custody:

| | Helix-held key | Own key |
| --- | --- | --- |
| Where | Hosted service only | Hosted service and self-hosted server |
| Who holds the private key | HelixID | The agent |
| How the agent signs | It asks HelixID: `POST /v1/agents/{did}/sign`, with the agent's API key | Locally, in its own process |
| Signer in the SDK | `HelixCustodialSigner` | `EnvSigner` |
| Conformance | Labelled `custody: helix` and left out of conformance claims. Its proofs still verify. | The conformant choice |
| Set-up | Create the agent and its API key. Nothing to install on the agent's host. | Run `helix init` on the agent's host |

DID hosting:

| | Helix hosting | Your own domain |
| --- | --- | --- |
| DID | A `did:web` under the HelixID domain | A `did:web` on your domain |
| DID document and Entity Card | Served by HelixID | Published by you. With an own key, `helix init` writes them; with a Helix-held key, HelixID returns them when it creates the agent. |
| Activation | Active at once | Active once both documents resolve from your domain. HelixID checks by itself; see [below](#own-key). |

The account defaults are `defaultKeyCustody` and `defaultDidHosting`. With no account setting, a new agent starts on a **Helix-held key with Helix hosting**. An account can change its defaults in the console's settings, and each agent can choose differently when it is created.

A self-hosted (open-source) server holds no agent or service keys. Its default is the agent's own key on Helix hosting, with the DID document and card served by the server or by you. It refuses `keyCustody: 'helix'` and every `/sign` call with `400 CUSTODY_HELIX_UNAVAILABLE`.

### Helix-held key (hosted default)

Create the agent in the console at [app.helixid.dev](https://app.helixid.dev) or through the API. HelixID generates the key and keeps it. With Helix hosting it also serves the agent's DID document and Entity Card (`card.json`); with your own domain, you publish them there and HelixID activates the agent once they resolve. Then open the **API keys** page and create a key for that agent. Each key belongs to one agent or one service, and an agent's key can only sign for that agent. The console refuses this until your email is verified.

The agent signs through `HelixCustodialSigner`, which calls `POST /v1/agents/{did}/sign`. With no options it reads `HELIX_AGENT_DID` and `HELIX_API_KEY`, and signs at `https://api.helixid.dev` (or at `HELIX_API_URL` when that is set):

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { HelixCustodialSigner } from '@helixid/sdk-js'

// Reads HELIX_AGENT_DID and HELIX_API_KEY (this agent's API key)
const signer = new HelixCustodialSigner()
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_sdk import HelixCustodialSigner

# Reads HELIX_AGENT_DID and HELIX_API_KEY (this agent's API key)
signer = HelixCustodialSigner()
```

</TabItem>
</Tabs>

You can also pass the values: `did` and `apiKey` (`api_key` in Python). Without an API key the signer refuses to build.

To move such an agent to its own key later, run `helix custody take --did <agent-did> --out ./agent --api-url https://api.helixid.dev` on the agent's host. It reads the agent's API key from `HELIX_API_KEY`, generates the new key there, and writes `signing-key.env` and `helix-agent.json`. Both keys stay listed for an overlap period, 24 hours by default. See [CLI](../sdk/cli.md).

### Own key

The agent holds its private key. HelixID only ever sees the public key.

Create the agent with the own-key choice (the console calls it **Self-custody**) and take the enrollment token you are given. Then, on the agent's host:

```bash
npm install -g @helixid/cli      # or: pip install helixid-sdk-py
helix init --token <enrollment-token> --out ./agent --api-url https://api.helixid.dev
```

Against a self-hosted server, pass its URL as `--api-url`. Without the flag, `helix` uses `HELIX_API_URL`, then `API_BASE_URL`, then `http://localhost:3000`.

`helix init` generates the key on that host and registers only the public key. It writes `did.json`, `card.json`, `signing-key.env` and `helix-agent.json` to `./agent`. `signing-key.env` holds the private key and sets `HELIX_AGENT_DID` and `HELIX_SIGNING_KEY`. Keep it secret, and load it where the agent runs:

```bash
set -a; . ./agent/signing-key.env; set +a
```

The agent then signs with `EnvSigner`. It reads the key from `HELIX_SIGNING_KEY` at each signature and never holds it. `fromEnv` (`from_env` in Python) finds the matching key id in the agent's published DID document:

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { EnvSigner } from '@helixid/sdk-js'

// Reads HELIX_AGENT_DID and HELIX_SIGNING_KEY
const signer = await EnvSigner.fromEnv()
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_sdk import EnvSigner

# Reads HELIX_AGENT_DID and HELIX_SIGNING_KEY
signer = EnvSigner.from_env()
```

</TabItem>
</Tabs>

With Helix hosting the agent is active as soon as `helix init` finishes. To host the DID document and card on your own domain instead, publish `did.json` and `card.json` there. There is nothing more to run. HelixID reads the two documents from your domain and activates the agent only when `did.json` is the document of that DID and lists the key you registered, and `card.json` is a valid Entity Card for the same DID and key. It checks:

- in `helix init`, right after enrolling, unless you pass `--no-activate`;
- in the background: first after 2 minutes, then twice as long each time, at most an hour apart, stopping after 3 days;
- when you click **Check now** on the agent in the console, which still works after the background checks stop;
- when you call `POST /v1/agents/:did/activate`, or `activateAgent()` (TypeScript) or `activate_agent()` (Python).

See [Hosting the documents on your own domain](../sdk/cli.md#hosting-the-documents-on-your-own-domain).

## DIDs

Agents, services and accounts that HelixID hosts are identified by `did:web` DIDs of this shape:

```
did:web:<domain>:<kind>:<random hex>
```

`<kind>` is `accounts`, `agents` or `services`. On the hosted service the domain is `api.helixid.dev`. A self-hosted server uses the domain set in `DID_DOMAIN`, and cannot host DIDs without it. An agent that hosts its own documents uses a `did:web` on its own domain instead. See [DIDs & Identity](../concepts/dids-and-identity.md).

## Running the server

The open-source server is [`helixid`](https://github.com/helixid/helixid). Its smallest setup needs **no external infrastructure** beyond the API process itself: SQLite storage, in-memory cache, and `did:web`.

Create `.env` at the repository root. The server loads `.env` (and `.env.<NODE_ENV>`) itself:

```bash
NODE_ENV=development
PORT=3000
API_BASE_URL=http://localhost:3000

HELIX_STORAGE_ADAPTER=sqlite             # the default is postgres, which needs DATABASE_URL
HELIX_SQLITE_PATH=./data/helixid.sqlite
HELIX_CACHE_ADAPTER=memory

DID_METHOD=web
DID_DOMAIN=localhost:3000                # needed to host agents' and services' DID documents

HELIX_ADMIN_API_KEY=dev-admin-key-change-in-production   # at least 16 characters
HELIX_SIGNING_KEY=<32-byte-ed25519-private-key-hex>     # HelixID's own issuer key
HELIX_KEY_STORE_KEK=<64 hex characters>                  # encrypts the user consent keys the server holds
```

Start the API:

```bash
pnpm install
pnpm dev
```

The server holds no agent or service keys. The one kind of key it holds is each user's consent key: a `did:key` it creates per user and service, which signs the service visa (a grant, `DelegationCredential`) when the user approves on the consent page. `HELIX_KEY_STORE_KEK` encrypts those keys. Without it the server falls back to `HOSTED_KEY_ENCRYPTION_KEY`, and outside production to a random key for the life of the process, so the consent keys become unreadable after a restart. In production the server refuses to start with neither set. Production also needs `AUDIT_RECORDER_SIGNING_KEY`, a separate key from `HELIX_SIGNING_KEY`.

Every call to the server's admin routes carries the admin key in the `x-admin-api-key` header. The full variable list, including Postgres and Redis, is in [Environment & Configuration](../self-hosting/configuration.md).

SQLite mode creates its own tables on first run and needs no migrations.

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

An agent can call a service on its own base visas (capability attestations, `CapabilityAttestationCredential`), with no service visa. A tool that needs a user's consent refuses such a call with `needs_authorization` and a link. The service signs its user in and sends them to Helix's consent page. There the user picks how long to allow the agent (5 minutes, 1 hour, 1 day, 7 days, 30 days, or the longest the service offers), can untick any of the requested scopes, and signs one service visa with their own key. A service visa is never renewed: when it ends, or the user withdraws it, the user is asked again.

`callWithConsent` runs that loop for one tool call. It sends the call with a request proof and any service visa it holds for this user at this service. On `needs_authorization` it checks the service's signature on the answer, asks Helix for a service visa the user already gave, and otherwise hands you the link, waits for the user (5 minutes by default) and sends the call again with the new service visa. The service visa travels in `_meta["org.kya-os/delegation-chain"]`.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { kyaos } from '@helixid/sdk-js'

// Sends one signed tools/call; throws with `status` when the service refuses it.
const send = async (request) => {
  const reply = await fetch('https://orders.example.com/mcp', {
    method: 'POST',
    headers: { 'content-type': 'application/json', accept: 'application/json, text/event-stream' },
    body: JSON.stringify({ jsonrpc: '2.0', id: crypto.randomUUID(), ...request }),
  })
  if (!reply.ok) throw Object.assign(new Error(`refused: ${reply.status}`), { status: reply.status })
  return (await reply.json()).result
}

const result = await kyaos.consent.callWithConsent(
  { name: 'refund_order', arguments: { orderId: 'ORD-1001' } },
  {
    signer,                                        // either signer from above
    serviceDid: 'did:web:orders.example.com',
    send,
    resolveDid: kyaos.verifier.createDidResolver(), // resolves the service's DID document
    appUserId: 'ada',                              // your app's own id for the user
    onAuthorizationRequired: ({ authorizationUrl }) => console.log(`Ask the user to open ${authorizationUrl}`),
  },
)
```

</TabItem>
<TabItem value="py" label="Python">

```python
import uuid
import requests
from helix_sdk import kyaos

class Refused(Exception):
    def __init__(self, status: int) -> None:
        super().__init__(f"refused: {status}")
        self.status = status

# Sends one signed tools/call; raises with `status` when the service refuses it.
def send(request):
    reply = requests.post(
        "https://orders.example.com/mcp",
        json={"jsonrpc": "2.0", "id": uuid.uuid4().hex, **request},
        headers={"accept": "application/json, text/event-stream"},
        timeout=30,
    )
    if not reply.ok:
        raise Refused(reply.status_code)
    return reply.json()["result"]

result = kyaos.consent.call_with_consent(
    {"name": "refund_order", "arguments": {"orderId": "ORD-1001"}},
    signer=signer,                                      # either signer from above
    service_did="did:web:orders.example.com",
    send=send,
    resolve_did=kyaos.verifier.create_did_resolver(),   # resolves the service's DID document
    app_user_id="ada",                                  # your app's own id for the user
    on_authorization_required=lambda prompt: print(f"Ask the user to open {prompt.authorization_url}"),
)
```

</TabItem>
</Tabs>

There is no chain file to keep. The service visa is held in memory per user and service, and filed at Helix under `appUserId` (`app_user_id` in Python; `forUser` and `for_user` are the earlier names and still work), so after a restart the SDK finds it again. Once a service asks for consent, a call without it fails with `ConsentFlowError` reason `for_user_required`. Pass `waitForUser: false` (`wait_for_user=False`) to get `status: 'authorization_required'` and the link back at once; the next call picks the service visa up after the user approved.

An agent that uses the official MCP client can connect through `helixTransport` (`helix_transport` in Python) instead. It signs every call and runs the same loop inside, with the user's id passed as `appUserId` (`app_user_id`).

See [Delegation & Service Visas](../concepts/delegation.md) for how service visas are issued, handed on to other agents, and revoked.
