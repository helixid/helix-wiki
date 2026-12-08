---
id: offline-verification
title: What "Offline Verification" Actually Means
sidebar_label: What "Offline Verification" Means
sidebar_position: 9
description: The precise claim — no synchronous call to the issuer to authorize this request — and the network reads that do happen.
---

# What "Offline Verification" Actually Means

HelixID does **not** claim that verification works offline.

The claim is narrower, and stronger for being narrow:

> **No synchronous call to the issuer asking it to vouch for this specific request.**

No token introspection. No authorization endpoint. Nothing on the issuer's side that has to be awake and reasoning about this call. That is the real contrast with routing every request through a token-minting bridge.

## Why the loose version is a liability

"Offline" and "no network" are trivially falsifiable — verification does make HTTP requests. An engineer who runs the demo with a packet capture finds them, and at that point every other claim is suspect.

The precise version survives being checked. That is the entire reason to prefer it:

| Loose claim | Precise claim |
| --- | --- |
| "Verification is offline / no network hop" | "No synchronous call to the issuer to authorize this request" |
| "Works fully offline" | "Static-document reads, all cacheable; everything else computed from the request" |
| "No issuer availability required" | "Needs the DID documents, Entity Cards and revocation bitstrings of the parties involved — static documents — never a live authorization call" |
| "Revocation works offline" | "Revocation is a static bitstring read, not a per-credential call to the issuer" |

:::warning[Standing rule]
Any documentation, launch copy, deck, or demo script that says "offline" without the "no call to the issuer's authorization logic" qualifier is wrong and should be corrected on sight.
:::

## Who talks to whom

There are three parties on a call, and it is worth being exact about which of them is on the network path.

| Hop | When | What it is |
| --- | --- | --- |
| Agent → HelixID | Before the call, only with a Helix-held key (hosted service) | The agent asks HelixID to sign the request proof (`POST /v1/agents/{did}/sign`). An agent that holds its own key signs locally and makes no such call. |
| Agent → service | The call | A normal MCP `tools/call`, with the request proof in `_meta`. |
| Service → published documents | On the call | Static reads: DID documents, Entity Cards and status lists. |
| Service → HelixID audit recorder | On the call, when the gate's built-in audit is on | The gate records what it decided (`POST /v1/audit/submissions`), before the tool runs. This reports a decision; it does not ask for one. By default (`best-effort`) a failed write is logged and the call still runs; in `required` mode the tool does not run without a receipt. |

The service verifies in its own process, with the gate. The HelixID API is never asked whether a call may go through. When an agent from another organization shows up, the organization behind it is never asked "should this request go through?" It only has to keep its static documents published.

So the accurate summary is: **verification runs inside the service, plus reads of public documents — and no call to anyone's authorization logic.**

`POST /v1/verify` exists on the API for callers that want HelixID to run the same verifier for them. It is a choice, not a step in the flow.

## The static reads

All of these are static documents. None is a question about your request.

| Read | What it fetches | Nature |
| --- | --- | --- |
| **DID resolution** | The DID document of the calling agent and of each signer it needs: the issuers of the agent's base visas (capability attestations, `CapabilityAttestationCredential`) and each agent along its chain of service visas (grants, `DelegationCredential`). A `did:key` (such as a user's consent key) is read from the DID itself, with nothing fetched. | Public keys. The same document every time until a key changes. |
| **Entity Card** | The calling agent's `card.json`, found through the `KyaOsEntityCard` entry in its DID document; for a chain, also the card of each agent that signed a service visa | The agent's base visas, one per scope. |
| **Revocation** | The status list of each credential's issuer — one bit per credential | One bitstring covers many credentials. A shared static file, not a per-credential lookup. |

Everything else — the proof's signature, its audience, the request hash, the nonce, the chain of service visas, the depth limits and the scope intersection — is computed from data already inside the request and those documents.

What the gate's verifier keeps between calls, by default:

- **DID documents and cards: nothing.** They are fetched for each verification. A service can pass its own `resolveDid` or `cards` to change that.
- **Status lists: 300 seconds** (`statusCacheTtl`), at most 60 seconds for high-privilege scopes. A tool that requires level `L3`, the gate's default, reads status live past that cache.
- **Nonces:** in memory, until each proof's window has passed.

Every fetch goes over HTTPS to a public address, follows only same-origin redirects, and gives up after 5 seconds or 1 MiB.

## Why this matters

The comparison that matters is not "network vs. no network." It is **static reads that cache** vs. **an authorization call that by design cannot cache**.

A token introspection endpoint must be asked fresh every time — being asked fresh is its entire purpose — and it must be asked of the party that issued the token. Across organizations that means the caller's identity provider is on the hot path of your service, and for a delegation chain, one such call per hop. A DID document and a status list are the same bytes for every verifier and every request, and a chain of any length is checked from the request itself.

See [Comparisons](../comparisons/why-not-just-use.md) for the OAuth contrast.

## Verifying this yourself

The honest way to check any of the above is a packet capture on the service while it verifies a call from an agent hosted on a *different* domain. You should see reads of that domain's DID documents, card and status lists, and no request to any authorization or token endpoint on that domain at any point. With the gate's built-in audit on, you will also see writes to the audit recorder — they come after the authorization decision, not as part of it.
