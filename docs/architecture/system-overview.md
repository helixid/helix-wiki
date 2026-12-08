---
id: system-overview
title: System Overview
sidebar_label: System Overview
sidebar_position: 1
description: The components of a HelixID deployment, the agent lifecycle end to end, and the major flows.
---

# System Overview

HelixID runs in two forms. The open-source server, [`helixid`](https://github.com/helixid/helixid), is built on [`@helixid/core`](../sdk/core.md), and you run it yourself. The hosted service runs the same core with accounts on top: its API is at `https://api.helixid.dev` and its console at `https://app.helixid.dev`. See [Self-Hosted vs Cloud](../self-hosting/self-hosted-vs-cloud.md).

| Component | What it is | Required? |
| --- | --- | --- |
| HelixID server: the open-source [`helixid`](https://github.com/helixid/helixid) on `@helixid/core`, or the hosted service | The API: agents, services, base visas (capability attestations), service visas (grants, `DelegationCredential`), consent, key custody, status lists, `did:web` hosting, audit log | Yes |
| SDK: [`@helixid/sdk-js`](../sdk/sdk-js.md) or [`helixid-sdk-py`](../sdk/sdk-py.md) | Inside the agent: the signers and the request proof | Yes |
| The gate: [`@helixid/mcp-middleware`](../integrations/mcp.md), or `helix_mcp_middleware` in `helixid-sdk-py` | Inside the service: verifies every call in the service's own process | Yes, for a service |
| Framework adapters | [LangChain](../integrations/langchain.md), [CrewAI](../integrations/crewai.md) | Optional |
| [Console](../self-hosting/console.md) | Web UI: agents, onboarding, audit trail. The hosted console adds accounts, services, connections and API keys | Optional |
| [`@helixid/cli`](../sdk/cli.md) / [`@helixid/mcp-server`](../sdk/mcp-server.md) | Tooling: `helix init` for agents that hold their own key, and local wallet, DID and status-list commands | Optional |

## Agent lifecycle, end to end

```
1. Agent created
   └── The owner chooses the scopes, how deep the agent may delegate
       (maxDelegationDepth, 0–5), and how its key is held
   └── The agent gets its passport (a DID) and one base visa per scope,
       signed by its account (the controller in its DID document)
   └── Its Entity Card (card.json), reachable from its DID document,
       lists its capabilities

2. Service visa (only when the agent acts for someone)
   └── A user approves on Helix's consent page: one service visa, signed
       with the user's key, for one agent at one service
   └── Or an agent signs a hand-off to another agent itself
   └── An agent can pass part of a service visa on to another agent

3. Agent signs a request proof
   └── kyaos.withRequestProof(call, signer, { audience, chain? })
   └── Bound to one request body and one service, with a nonce,
       valid 60 seconds at most

4. Agent calls the service
   └── A normal MCP JSON-RPC tools/call, POSTed to the service's /mcp,
       with the proof in _meta["org.kya-os/request-proof"]
       (and the chain in _meta["org.kya-os/delegation-chain"])

5. Service verifies — the gate, in the service's own process
   ├── Resolves the agent's DID document and Entity Card
   ├── The request proof: signature, audience, request body, nonce, window
   ├── The base visas, and each service visa in the chain
   └── Revocation status → effective scopes

6. Decision → the gate checks the scopes the tool needs:
   allowed (the tool runs), needs_authorization (a signed caller
   with no service visa gets a link to ask the user), or denied
   (an error and a reason code)

7. Audit → the gate sends the decision to the audit log by itself —
   refusals included
```

Step 5 does not call the HelixID API. It is never a call to the agent's issuer asking whether this particular request is allowed; see [What "Offline Verification" Actually Means](../concepts/offline-verification.md).

## The trust boundaries

Three separations do the real work:

- **The agent's owner decides its scopes.** Only the owner decides which base visas an agent holds and how deep it may delegate. An agent cannot give itself authority. A consent request for a scope the agent holds no base visa for is refused.
- **Consent belongs to the user.** A user's approval is one service visa for one agent at one service, signed with the user's key. Helix never signs the first service visa of a chain. See [Who Issues What](../concepts/two-issuer-model.md).
- **The service owns the decision.** Verification returns facts — who is calling, with what scopes. Whether that is enough for this tool is the service's scope map.

Where the agent's private key lives is a choice. On the hosted service a Helix-held key is the default: HelixID keeps it and signs when the agent asks. With its own key, the agent holds it and HelixID never sees it. The open-source server supports only agents that hold their own key. See [Security Model](../security/security-model.md#key-custody).

On the hosted service, Helix can also link an agent to a user's account at another service, GitHub first. See [Connections](../concepts/connections.md).

## Major flows

Each of these maps to concrete surfaces in the [SDK](../sdk/sdk-js.md), [HTTP API](../sdk/http-api.md), and [CLI](../sdk/cli.md) references.

### 1. Create an agent → call a service → verify

| Step | Surfaces |
| --- | --- |
| Create an agent | The console, or `POST /v1/agents` |
| Enroll an agent that holds its own key | `helix init`, `helix activate` |
| Sign a request | `kyaos.withRequestProof()` / `kyaos.with_request_proof()`, with `HelixCustodialSigner` (`POST /v1/agents/{did}/sign`) or `EnvSigner` |
| Verify | `helixMcpGate()` / `HelixMcpGate`; `POST /v1/verify` for callers that want HelixID to run the verifier |
| Enforce scope | The gate's `toolScopes`; `filterToolsByScope()` on the agent side |

### 2. Services and user consent

| Step | Surfaces |
| --- | --- |
| Create a service | `POST /v1/services` on a self-hosted server; on the hosted service, the console |
| Ask for consent | The gate answers `needs_authorization` with a link to the service's own login page and a resume token |
| Send the user to Helix | The service signs a consent request (`POST /v1/consent/requests`), signs its user in, and sends them to `GET /consent/:id` with a single-use consent pass |
| Find the service visa | `GET /v1/consent/requests/:id`, `POST /v1/consent/grants`, `POST /v1/consent/challenges` |
| Retry | The agent retries with the resume token and the service visa |
| Withdraw | `POST /v1/consent/withdrawals` |

On the agent side, `kyaos.consent.callWithConsent()` and `helixTransport()` run this flow.

### 3. Service visas and delegation

| Step | Surfaces |
| --- | --- |
| Allow delegation | `maxDelegationDepth` on the agent |
| Start a chain at consent | The consent flow above: the user's key signs the first service visa |
| Start a chain with a hand-off | `kyaos.handOff()` / `hand_off()`: claims a status entry (`POST /v1/status-list/entries`), signs the service visa, sends Helix a copy (`POST /v1/status-list/links`) |
| Delegate further for an agent with a Helix-held key | `POST /v1/grants/:id/hops` |
| Read a chain | `GET /v1/grants/:id/chain` |
| Revoke, with every service visa below | `DELETE /v1/grants/:id` |

### 4. Revocation

| Step | Surfaces |
| --- | --- |
| Revoke a credential, as its issuer or an ancestor issuer | `POST /v1/revocations` with a signed request (cascades to every service visa below) |
| Revoke one credential by id | `POST /v1/vcs/:vcId/revoke`, `HelixClient.revokeVC()` (no cascade) |
| Revoke a service visa | `DELETE /v1/grants/:id` |
| Revoke one scope of an agent | `DELETE /v1/agents/:did/attestations/:capability` |
| Revoke an agent | `POST /v1/agents/:did/revoke`: its base visas, every service visa it issued, and its DID. On the hosted service it also ends all its connections |
| Check status | `GET /v1/vcs/:vcId/status`, `HelixClient.checkVCStatus()` |
| Read a status list | `GET /v1/status-list/:listId`, `HelixClient.getStatusList()` |
| Hear about revocations | `GET /v1/events/revocations` (Server-Sent Events), or webhook push |

An issuer that keeps its own status list in a local wallet uses `helix status-list create` and `helix revoke` on that file.

### 5. DID lifecycle

| Step | Surfaces |
| --- | --- |
| Create DID | `POST /v1/dids`, `HelixClient.createDID()` |
| Resolve DID | `GET /v1/dids/:did`, `HelixClient.resolveDID()` |
| Add / remove service endpoint | `POST /v1/dids/:did/services`, `DELETE /v1/dids/:did/services/:endpointId` |
| Deactivate DID | `POST /v1/dids/:did/deactivate`, `HelixClient.deactivateDID()` |
| Create an issuer DID in a local wallet | `helix did create` |

The open-source server registers these routes without any key check it can pass, so every write answers `403 ADMIN_AUTH_REQUIRED` there; agent and service DIDs are created with the agent or service instead. On the hosted service, the account that owns a DID may write it.

### 6. User DID challenge verification

`POST /v1/challenges` issues a challenge for a user DID; the user signs it; `POST /v1/challenges/:challengeId/verify` confirms the signature. SDK: `HelixClient.requestUserChallenge()` and `verifyUserChallenge()`. `@helixid/core`'s server and the open-source server serve these routes; the hosted service does not.

## Standards foundation

| Standard | What it does |
| --- | --- |
| W3C DID Core 1.0 | Decentralized identifiers — structure, resolution, control |
| W3C VC Data Model 2.0 | Verifiable credentials — structure, proofs |
| W3C Bitstring Status List | Credential revocation |
