---
id: local-verification
title: Example Scripts
sidebar_label: Example Scripts
sidebar_position: 5
description: Standalone scripts for signing a request proof, verifying it through the API and in-process, and revocation.
---

# Example Scripts

Small, self-contained scripts in [`examples/`](https://github.com/helixid/helixid/tree/main/examples) that exercise one behaviour each. They run against an API you start yourself. None needs an LLM or Docker.

Start the API first, with `HELIX_ADMIN_API_KEY` set in `.env`:

```bash
set -a; source .env; set +a
pnpm dev
```

Run the scripts from the repository root in another terminal, with the same `HELIX_ADMIN_API_KEY` (and `HELIX_API_URL` if the API is not on `http://localhost:3000`).

## What every script sets up

Each script builds its own small world:

1. it creates a service;
2. it creates agents that hold their own keys (`POST /v1/agents`) and runs `helix init` for them, so every agent's key is generated locally and only its public half reaches the API;
3. it issues a grant for each agent at the service (`POST /v1/grants`);
4. each agent signs a request proof for each tool call with its own key.

The admin key is used for set-up only. It never signs as an agent.

## The scripts

| Command | What it does |
| --- | --- |
| `pnpm example:request-proof` | One call verified through `POST /v1/verify`, then the refusals a verifier must make: an action the grant does not allow, the same proof sent again, and a call after the grant was revoked |
| `pnpm example:self-verify` | The service runs every check itself, in-process, with `createLocalVerifier` from `@helixid/mcp-middleware`. It then shows each check refusing on purpose: another request body, another audience, a reused nonce, a hop wider than its parent, a revoked hop |
| `pnpm example:revocation-check` | The agent's identity credential is revoked (`POST /v1/vcs/:id/revoke`), the bit is set on the status list, and the next call is refused. A replacement agent is enrolled, and its credential renewed (`POST /v1/vcs/:id/renew`) |
| `pnpm example:delegation-demo` | Agent-to-agent delegation. See [Delegation Chain](./delegation-chain.md) |

## What to notice

- **Two ways to verify, one verifier.** `request-proof` asks the API (`POST /v1/verify`); `self-verify` runs the same checks in the service's own process. A service normally does the second, through the gate, and the API is not asked per call.
- **A proof is single-use.** The same proof sent twice is refused the second time. It is also bound to one request body and one service, so changing either refuses it.
- **A grant bounds the agent.** An action the grant does not allow is refused, even when the agent is attested for it.
- **Revocation takes effect on the next call.** Nothing is rotated; the verifier reads the status list.

What neither path involves is a synchronous call to the agent's *issuer* asking it to vouch for this specific request. See [What "Offline Verification" Actually Means](../concepts/offline-verification.md).

:::warning[Use the SDK for the cryptography]
The scripts use `kyaos.withRequestProof` to sign and the SDK's verifier to check. Do the same rather than re-implementing canonicalization, hashing or signature checks.
:::
