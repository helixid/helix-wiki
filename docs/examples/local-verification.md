---
id: local-verification
title: Example Scripts
sidebar_label: Example Scripts
sidebar_position: 5
description: Standalone scripts for signing a request proof, verifying it through the API and in-process, revocation and delegation.
---

# Example Scripts

Small, self-contained scripts in [`examples/`](https://github.com/helixid/helixid/tree/main/examples) that exercise one behaviour each. They run against an API you start yourself. None needs an LLM or Docker.

Start the API first, with `HELIX_ADMIN_API_KEY` set in `.env` (see [Scripts (local API)](./overview.md#scripts-local-api) for the full set-up):

```bash
set -a; source .env; set +a
pnpm dev
```

Run the scripts from the repository root in another terminal, with the same `HELIX_ADMIN_API_KEY` (and `HELIX_API_URL` if the API is not on `http://localhost:3000`).

## What every script sets up

Each script builds its own small world:

1. it registers a service (`POST /v1/services`);
2. it creates agents that hold their own keys (`POST /v1/agents` with `keyCustody: 'self'`) and runs `helix init` for them, so every agent's key is generated locally and only its public half reaches the API. Each agent gets a base visa (a capability attestation, `CapabilityAttestationCredential`) for each scope it is created with;
3. one agent hands work to another with a service visa (a delegation link, `DelegationCredential`) it signs itself (`kyaos.handOff`). This is the first service visa in the chain the calling agent carries. HelixID signs nothing: it keeps a copy of the service visa and hosts its revocation entry on the signing agent's own status list;
4. the calling agent signs a request proof for each tool call with its own key, carrying the chain.

The service's policy is the KYA-OS default: it accepts only a verdict whose `level` is `L3`, which needs a live status read. A verdict from cached status lists is at most `L2`.

The admin key is used for set-up only. It never signs as an agent.

## The scripts

| Command | What it does |
| --- | --- |
| `pnpm example:request-proof` | A dispatcher agent hands a catalog agent the work. One call verified through `POST /v1/verify`, then the refusals a verifier must make: an action the chain does not allow (`action_not_delegated`) and the same proof sent again (`nonce_replayed`). Then the same kind of call verified from the status cache (`L2`, refused by the policy) and with a live read (`L3`, accepted). Last, the dispatcher revokes the service visa it handed on, and the next call is refused (`status_revoked`) |
| `pnpm example:self-verify` | The service runs every check itself, in-process, with `createLocalVerifier` from `@helixid/mcp-middleware`. It prints what the verifier reads (the agent's DID document, its signing keys, the capabilities its card attests), verifies one call, then shows each check refusing on purpose: a changed request body (`request_hash_mismatch`), a proof for another service (`audience_mismatch`), a reused proof (`nonce_replayed`), an action the chain does not allow (`action_not_delegated`), a cached status read (`L2`), and a revoked service visa (`status_revoked`) |
| `pnpm example:revocation-check` | The catalog agent's base visa for the scope is revoked (`POST /v1/vcs/:id/revoke`): its bit is set on the status list, its status reads `revoked`, and the next call is refused. A replacement agent is enrolled and handed the work, and its calls pass while the old agent stays refused. Renewing the replacement's base visa is refused (`POST /v1/vcs/:id/renew` answers `VALIDATION_ERROR`): a base visa is issued again by its issuer, never renewed |
| `pnpm example:delegation-demo` | Agent-to-agent delegation. See [Delegation Chain](./delegation-chain.md) |

Each script ends by saying whether every verdict was the one it expected, for example `All six verdicts are as expected.`, and exits non-zero if not.

Revoking a whole agent, with all its base visas and the service visas it signed, is `POST /v1/agents/:did/revoke`. The [Travel Concierge demo](./travel-concierge.md#use-case-3--revoked-agent) does that.

## What to notice

- **Two ways to verify, one verifier.** `request-proof` asks the API (`POST /v1/verify`); `self-verify` runs the same checks in the service's own process. A service normally does the second, through the gate, and the API is not asked per call.
- **A proof is single-use.** The same proof sent twice is refused the second time. It is also bound to one request body and one service, so changing either refuses it.
- **A chain bounds the agent.** A call that carries a chain gets only what the chain allows, even when the agent holds base visas for more.
- **Revocation takes effect on the next call that reads status live.** Nothing is rotated; the verifier reads the status list. A cached read can miss a fresh revocation, which is why the policy refuses a verdict below `L3`.

What neither path involves is a synchronous call to the agent's *issuer* asking it to vouch for this specific request. See [What "Offline Verification" Actually Means](../concepts/offline-verification.md).

:::warning[Use the SDK for the cryptography]
The scripts use `kyaos.withRequestProof` to sign and the SDK's verifier to check. Do the same rather than re-implementing canonicalization, hashing or signature checks.
:::
