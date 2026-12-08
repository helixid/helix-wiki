---
id: system-overview
title: System Overview
sidebar_label: System Overview
sidebar_position: 1
description: The components of a HelixID deployment, the agent lifecycle end to end, and the major flows.
---

# System Overview

A HelixID deployment has a small number of moving parts.

| Component | What it is | Required? |
| --- | --- | --- |
| HelixID server ([`helixid`](https://github.com/helixid/helixid), built on `@helixid/core`) | The API — agents, services, credentials, grants, consent, key custody, status lists, `did:web` hosting, audit log | Yes |
| SDK — [`@helixid/sdk-js`](../sdk/sdk-js.md) or [`helixid-sdk-py`](../sdk/sdk-py.md) | Inside the agent: the signers and the request proof | Yes |
| The gate — [`@helixid/mcp-middleware`](../integrations/mcp.md) or `helix_mcp_middleware` | Inside the service: verifies every call in-process | Yes, for a service |
| Framework adapters | [LangChain](../integrations/langchain.md), [CrewAI](../integrations/crewai.md) | Optional |
| [Console](../self-hosting/console.md) | Operator web UI — agents, onboarding, audit trail | Optional |
| [`@helixid/cli`](../sdk/cli.md) / [`@helixid/mcp-server`](../sdk/mcp-server.md) | Operator tooling, including `helix init` for agents that hold their own key | Optional |

## Agent lifecycle, end to end

```
1. Agent created
   └── The owner chooses the scopes and how the key is held:
       a Helix-held key (the default), or the agent's own key
   └── The agent gets a DID, one AgentIdentityCredential and one
       CapabilityAttestationCredential per scope
   └── The credentials are published on its Entity Card (card.json),
       reachable from its DID document

2. Grant (only when the agent acts under one)
   └── The party the agent acts for issues a root hop for one service,
       or a user approves through the consent link
   └── An agent can pass part of it on as a further hop

3. Agent signs a request proof
   └── kyaos.withRequestProof(call, signer, { audience, chain? })
   └── Bound to one request body and one service, with a nonce,
       valid 60 seconds at most

4. Agent calls the service
   └── A normal MCP JSON-RPC tools/call, POSTed to the service's /mcp,
       with the proof (and the chain) in _meta

5. Service verifies — the gate, in the service's own process
   ├── Resolves the agent's DID document and Entity Card
   ├── The request proof: signature, audience, request body, nonce, window
   ├── The attestations, and each hop of the grant
   └── Revocation status → effective scopes

6. Decision → the gate checks the scopes the tool needs:
   allowed (the tool runs) or denied (an error and a reason code)

7. Audit → the gate sends the decision to the audit log by itself —
   refusals included
```

Step 5 does not call the HelixID API. It is never a call to the agent's issuer asking whether this particular request is allowed; see [What "Offline Verification" Actually Means](../concepts/offline-verification.md).

## The trust boundaries

Three separations do the real work:

- **The agent's owner decides its scopes.** Only the owner decides what an agent is attested for and how deep it may delegate. An agent cannot grant itself authority.
- **Consent belongs to the user.** A user's approval is a grant for one agent at one service. See [Who Issues What](../concepts/two-issuer-model.md).
- **The service owns the decision.** Verification returns facts — who is calling, with what scopes. Whether that is enough for this tool is the service's scope map.

Where the agent's private key lives is a choice. With a Helix-held key, the default, HelixID keeps it and signs when the agent asks. With its own key, the agent holds it and HelixID never sees it. See [Security Model](../security/security-model.md#key-custody).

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
| Create a service | `POST /v1/services` |
| Ask for consent | The gate answers `needs_authorization` with a consent link and a resume token |
| Retry | The agent retries with the resume token |

### 3. Grants and delegation

| Step | Surfaces |
| --- | --- |
| Allow delegation | `maxDelegationDepth` on the agent |
| Issue the root hop | `POST /v1/grants` |
| Delegate further | `POST /v1/grants/:id/hops` |
| Read a chain | `GET /v1/grants/:id/chain` |
| Revoke, with every hop below | `DELETE /v1/grants/:id` |

### 4. Revocation

| Step | Surfaces |
| --- | --- |
| Revoke a credential | `POST /v1/vcs/:vcId/revoke`, `HelixClient.revokeVC()`, `helix revoke` |
| Revoke a grant | `DELETE /v1/grants/:id` |
| Check status | `GET /v1/vcs/:vcId/status`, `HelixClient.checkVCStatus()` |
| Publish/read status list | `GET /v1/status-list/:listId`, `POST /v1/status-list`, `HelixClient.getStatusList()`, `helix status-list create` |

### 5. DID lifecycle

| Step | Surfaces |
| --- | --- |
| Create DID | `POST /v1/dids`, `HelixClient.createDID()`, `helix did create` |
| Resolve DID | `GET /v1/dids/:did`, `HelixClient.resolveDID()` |
| Add / remove service endpoint | `POST /v1/dids/:did/services`, `DELETE /v1/dids/:did/services/:endpointId` |
| Deactivate DID | `POST /v1/dids/:did/deactivate`, `HelixClient.deactivateDID()` |

### 6. User DID challenge verification

`POST /v1/challenges` issues a challenge for a user DID; the user signs it; `POST /v1/challenges/:challengeId/verify` confirms the signature. SDK: `HelixClient.requestUserChallenge()` and `verifyUserChallenge()`.

## Standards foundation

| Standard | What it does |
| --- | --- |
| W3C DID Core 1.0 | Decentralized identifiers — structure, resolution, control |
| W3C VC Data Model 2.0 | Verifiable credentials — structure, proofs |
| W3C Bitstring Status List | Credential revocation |
