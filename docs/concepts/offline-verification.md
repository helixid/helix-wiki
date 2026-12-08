---
id: offline-verification
title: What "Offline Verification" Actually Means
sidebar_label: What "Offline Verification" Means
sidebar_position: 8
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
| "No issuer availability required" | "Needs the agent's DID document, its Entity Card and the revocation bitstring — static documents — never a live authorization call" |
| "Revocation works offline" | "Revocation is a static bitstring read, not a per-credential call to the issuer" |

:::warning[Standing rule]
Any documentation, launch copy, deck, or demo script that says "offline" without the "no call to the issuer's authorization logic" qualifier is wrong and should be corrected on sight.
:::

## Who talks to whom

There are three parties on a call, and it is worth being exact about which of them is on the network path.

| Hop | When | What it is |
| --- | --- | --- |
| Agent → HelixID | Before the call, only with a Helix-held key | The agent asks HelixID to sign the request proof (`POST /v1/agents/{did}/sign`). An agent that holds its own key signs locally and makes no such call. |
| Agent → service | The call | A normal MCP `tools/call`, with the request proof in `_meta`. |
| Service → published documents | On the call | Static reads: the agent's DID document, its Entity Card and status lists. |

The service verifies in its own process, with the gate. The HelixID API is not asked per call. When an agent from another organization shows up, the organization behind it is never asked "should this request go through?" It only has to keep its static documents published.

So the accurate summary is: **verification runs inside the service, plus reads of the agent's public documents — and no call to anyone's authorization logic.**

`POST /v1/verify` exists on the API for callers that want HelixID to run the same verifier for them. It is a choice, not a step in the flow.

## The static reads

All of these are static documents. None is a question about your request.

| Read | What it fetches | Nature |
| --- | --- | --- |
| **DID resolution** | The DID document of each signer: the calling agent, and each party along a grant's chain | Public keys. The same document every time until a key changes. |
| **Entity Card** | The agent's `card.json`, reachable from its DID document | The agent's identity credential and its attestations. |
| **Revocation** | The status list — read one bit per credential | One bitstring covers many credentials. A shared static file, not a per-credential lookup. |

Everything else — the proof's signature, its audience, the request hash, the nonce, the grant's chain and the scope intersection — is computed from data already inside the request.

## Why this matters

The comparison that matters is not "network vs. no network." It is **static reads that cache** vs. **an authorization call that by design cannot cache**.

A token introspection endpoint must be asked fresh every time — being asked fresh is its entire purpose — and it must be asked of the party that issued the token. Across organizations that means the caller's identity provider is on the hot path of your service, and for a delegation chain, one such call per hop. A DID document and a status list are the same bytes for every verifier and every request, and a chain of any length is checked from the request itself.

See [Comparisons](../comparisons/why-not-just-use.md) for the OAuth contrast.

## Verifying this yourself

The honest way to check any of the above is a packet capture on the service while it verifies a call from an agent hosted on a *different* domain. You should see reads of that domain's DID document, card and status list, and no request to any authorization or token endpoint on that domain at any point.
