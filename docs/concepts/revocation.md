---
id: revocation
title: Revocation
sidebar_label: Revocation
sidebar_position: 7
description: How Bitstring Status List revocation works, why it is a shared static document, and how to manage cache staleness.
---

# Revocation

Revoking an API key means rotating it everywhere it was ever used. Revoking a HelixID credential means flipping **one bit** in a document the issuer already publishes. Nothing else has to change, and the agent's other credentials keep working.

HelixID uses a [W3C **Bitstring Status List** v1.0](https://www.w3.org/TR/vc-bitstring-status-list/): a gzip-compressed, base64url-encoded bitstring in which each credential the issuer has signed owns one index. `0` means active; `1` means revoked.

## Why a bitstring and not a revocation list

The obvious design — publish a list of revoked credential IDs — was considered and rejected for two reasons:

- **It leaks.** A list of revoked IDs tells anyone who reads it exactly which credentials were revoked and how many. A bitstring index reveals nothing on its own.
- **It doesn't cache.** Checking one ID against a registry is a per-credential network call to the issuer. A bitstring is one shared static file covering every credential from that issuer, so it caches well, sits happily on a CDN, and does not tell the issuer which credential a verifier was curious about.

That second property is what keeps revocation off the [issuer's authorization path](./offline-verification.md). Verification reads a document; it never asks the issuer a question about this request.

## Checking a status bit

The verifier does this on every call, for the agent's base visas (capability attestations, `CapabilityAttestationCredential`) and for every service visa (a grant, `DelegationCredential`) in the chain it carries. It verifies the list's own signature before it reads a bit. To read a bit by hand:

1. Fetch the status list from `vc.credentialStatus.statusListCredential`.
2. Decode `encodedList` — base64url decode, then gzip decompress.
3. Read the bit at `statusListIndex`.
4. `0` → active. `1` → revoked.

A list that cannot be fetched, is malformed, or whose signature does not verify, reads as revoked. HelixID answers `503 STATUS_LIST_UNSIGNED` for a list whose issuer holds its own key and has not yet signed the current bits; that too reads as revoked.

## Whose list it is

There is one list per issuer DID, signed by that issuer. A credential's revocation entry sits on the list of the party that signed it:

| Credential | Signed by | Its list |
| --- | --- | --- |
| Base visa | The account that controls the agent's DID | The account's list |
| Service visa given at consent | The user, with the key HelixID keeps for them at that service | The user's own list |
| A service visa an agent signs (a hand-off, or one it passes on under a chain it holds) | That agent | The agent's own list |

HelixID hosts these lists. It signs a list itself only for an issuer whose key it holds; an issuer that holds its own key fetches the unsigned list, signs it and puts it back.

A verifier reads a list for a credential only when the list's `issuer` is that credential's issuer, unless its configuration binds the list's URL to another issuer (`statusListIssuers`). A service does not have to configure anything to accept agents hosted by HelixID.

An agent has no identity credential, so a card HelixID serves carries no revocation entry of its own. An agent as a whole is revoked as described below.

## Revoking an agent

```bash
POST /v1/agents/:did/revoke
```

This revokes every active base visa the agent holds and every service visa it issued, each with every service visa below it. Then its DID is deactivated: HelixID stops serving the agent's `did.json` and `card.json` (they answer `410`), refuses service visas to it, and signs nothing more for it. It cannot be undone. Calling it again revokes anything the agent gained since and changes nothing else. The answer lists `revokedAttestations`, `revokedLinks` and `didDeactivated`.

Service visas other parties gave the agent stay theirs to revoke, but they no longer help it: a call is refused once the agent's base visas are revoked and its DID document is gone.

On a self-hosted server this needs the admin key. On the hosted service the account that owns the agent revokes it from the console (**Revoke agent**), and revoking it also ends every [connection](./connections.md) the agent holds at once — their service visas, the upstream tokens HelixID keeps and any live GitHub installation tokens — audited as `delegation.revoked` with reason `agent_revoked`.

## Revoking a credential

| What | How | Cascades |
| --- | --- | --- |
| One credential | `POST /v1/vcs/:vcId/revoke`, or `HelixClient.revokeVC(vcId)` | No |
| The base visas for one scope | `DELETE /v1/agents/:did/attestations/:capability` | No |
| A service visa and every service visa below it | `DELETE /v1/grants/:id` | Yes |
| A service visa given at consent | The service or the agent withdraws it: `POST /v1/consent/withdrawals` | Yes |
| Any credential, by a party allowed to revoke it | `POST /v1/revocations` with a request the revoker signs (`kya-os-revocation+jwt`) | Yes |

`POST /v1/revocations` needs no API key. The revoker signs the request with its own key, and HelixID accepts it from the credential's direct issuer, any issuer above it in its chain, or the issuer of the chain's first service visa — never from the credential's subject. A self-hosted server also accepts `{credentialId, revoker}` with the admin key, signing as a revoker whose key it holds.

On a self-hosted server the other routes need the `x-admin-api-key` header. On the hosted service an account revokes its own agents' credentials from the console. Revoking one base visa never revokes the agent.

Through the CLI, for an issuer that hosts its own status-list file:

```bash
helix revoke --vc-id <vcId> --status-list ./public/status/1.json --wallet issuer.enc
```

To check the current state of one credential, `HelixClient.checkVCStatus(vc)` returns `active`, `revoked`, or `expired`.

Each revocation sets the bit, republishes the list, records one audit event per credential and sends one revocation signal per credential.

## Revocation signals

HelixID also announces each revocation, so a verifier can drop its cached copy at once: as a signed event (an RFC 8417 Security Event Token naming only the credential id) on the stream `GET /v1/events/revocations` (server-sent events), and pushed to webhooks (RFC 8935) set with `REVOCATION_WEBHOOK_URLS`. The gate's `createRevocationSignalClient` listens to them. A signal is a cache hint: it never revokes anything by itself, and the status list stays the authority.

## Hosting a status list

| Operation | Surface |
| --- | --- |
| Serve the signed list | `GET /v1/status-list/:listId` — no key; `Cache-Control: no-cache` with an `ETag`, `304` on `If-None-Match` |
| Get the current bits to sign (an issuer that holds its own key) | `GET /v1/status-list/:listId/unsigned` |
| Put back the list its issuer signed | `PUT /v1/status-list/:listId` — accepted only with the stored bits and a proof by the issuer's key |
| Create a list | `POST /v1/status-list` — requires `x-admin-api-key` |
| Claim an entry on your own list, for a service visa you sign | `POST /v1/status-list/entries` with a request the agent signs |
| Hand HelixID the copy of a service visa you signed | `POST /v1/status-list/links` with a request the agent signs |
| Create a signed list file yourself | `helix status-list create --length <bits> --output <path> --base-url <url> --wallet <path>` |

A list served by HelixID holds 131,072 entries, is valid for an hour (`STATUS_LIST_TTL_SECONDS`, default `3600`) and is signed again five minutes before it ends.

`helix did create --method web` creates the issuer's initial status list file by default. Pass `--no-status-list` to skip it.

Each service visa in a [delegation chain](./delegation.md) gets its own status entry when it is issued, so each can be revoked individually.

## Cache staleness is the real operational parameter

The gap between flipping a bit and every verifier noticing is bounded by caching, and this is the part worth configuring deliberately.

Two caches sit between the bit and a decision:

- **The service's own status cache.** The verifier inside the gate keeps the lists it has read for `statusCacheTtl`, 300 seconds by default, and at most 60 seconds for scopes it marks high-privilege. A tool that requires level `L3` — the gate's default minimum — reads status live, past the cache: a cached read is not fresh, and fresh status is part of `L3`. A revocation signal drops the cached copy at once.
- **HTTP caching of the list.** `GET /v1/status-list/:listId` is served `no-cache` with an `ETag`, so a CDN or proxy between the issuer and a verifier must revalidate before it hands out a copy.

The configurable TTLs are listed in [Performance & Caching](../architecture/performance-and-caching.md).

:::caution[Over-aggressive caching causes use-after-revocation]
A long status-list TTL means a revoked agent keeps working until the cached copy expires. This is a security trade-off, not a performance knob — pick the lifetime from how fast you need revocation to take effect, and treat it as part of your threat model.
:::

## What revocation does not cover

- **Expiry is separate.** A credential past `validUntil` is rejected regardless of its status bit. Base visas and service visas always carry a `validUntil`.
- **Revoking a parent revokes the branch.** Revoking a service visa in a [delegation chain](./delegation.md) revokes every service visa below it. `POST /v1/vcs/:vcId/revoke` does not cascade.
- **Revoking a service visa does not revoke the agent.** The agent's base visas and its service visas at other services are untouched.

## Seeing it run

[Use case 3 of the Travel Concierge demo](../examples/travel-concierge.md) revokes a live agent mid-session: the agent's next call is refused because the status-list bit is now set. The standalone revocation script is described under [Example Scripts](../examples/local-verification.md).
