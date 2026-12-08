---
id: revocation
title: Revocation
sidebar_label: Revocation
sidebar_position: 7
description: How Bitstring Status List revocation works, why it is a shared static document, and how to manage cache staleness.
---

# Revocation

Revoking an API key means rotating it everywhere it was ever used. Revoking a HelixID credential means flipping **one bit** in a document the issuer already publishes. Nothing else has to change, and the agent's other credentials keep working.

HelixID uses a [W3C **Bitstring Status List**](https://www.w3.org/TR/vc-bitstring-status-list/): a gzip-compressed, base64url-encoded bitstring in which each credential the issuer has signed owns one index. `0` means active; `1` means revoked.

## Why a bitstring and not a revocation list

The obvious design — publish a list of revoked credential IDs — was considered and rejected for two reasons:

- **It leaks.** A list of revoked IDs tells anyone who reads it exactly which credentials were revoked and how many. A bitstring index reveals nothing on its own.
- **It doesn't cache.** Checking one ID against a registry is a per-credential network call to the issuer. A bitstring is one shared static file covering every credential from that issuer, so it caches well, sits happily on a CDN, and does not tell the issuer which credential a verifier was curious about.

That second property is what keeps revocation off the [issuer's authorization path](./offline-verification.md). Verification reads a document; it never asks the issuer a question about this request.

## Checking a status bit

The verifier does this on every call, for the agent's credentials and for every hop of the grant it carries. It verifies the list's own signature before it reads a bit. To read a bit by hand:

1. Fetch the status list from `vc.credentialStatus.statusListCredential`.
2. Decode `encodedList` — base64url decode, then gzip decompress.
3. Read the bit at `statusListIndex`.
4. `0` → active. `1` → revoked.

A list that cannot be fetched, or whose signature does not verify, reads as revoked.

## Whose list it is

The agent's identity credential is issued by its account's DID, the `controller` named in the agent's DID document. Its revocation entry sits on the account's status list. That list is signed with the account's key and hosted by the HelixID API.

A verifier accepts the list behind an agent's card when it is signed by that controller. A service does not have to configure anything to accept agents hosted by HelixID.

## Revoking a credential

Through the API (requires `x-admin-api-key`):

```bash
POST /v1/vcs/:vcId/revoke
```

Through the SDK:

```typescript
await client.revokeVC(vcId)
```

A grant is revoked with its own route, which revokes a hop and every hop below it:

```bash
DELETE /v1/grants/:id
```

Through the CLI, for an issuer that hosts its own status-list file:

```bash
helix revoke --vc-id <vcId> --status-list ./public/status/1.json --wallet issuer.enc
```

To check the current state of one credential, `HelixClient.checkVCStatus(vc)` returns `active`, `revoked`, or `expired`.

## Hosting a status list

| Operation | Surface |
| --- | --- |
| Serve the list publicly | `GET /v1/status-list/:listId` — cacheable for 5 minutes |
| Create or replace a list | `POST /v1/status-list` — requires `x-admin-api-key` |
| Create a signed list file | `helix status-list create --length <bits> --output <path> --base-url <url> --wallet <path>` |

`helix did create --method web` creates the issuer's initial status list by default. Pass `--no-status-list` to skip it.

Each hop of a [grant](./delegation.md) gets its own status entry when it is issued, so each can be revoked individually.

## Cache staleness is the real operational parameter

The gap between flipping a bit and every verifier noticing is bounded by caching, and this is the part worth configuring deliberately.

Two caches sit between the bit and a decision:

- **The service's own status cache.** The verifier inside the gate can keep the status lists it has read (its `statusCache` setting).
- **HTTP caching of the list.** `GET /v1/status-list/:listId` is served as cacheable for 5 minutes, so anything between the issuer and a remote verifier — a CDN, a proxy — may hold a copy that long.

The configurable TTLs are listed in [Performance & Caching](../architecture/performance-and-caching.md).

:::caution[Over-aggressive caching causes use-after-revocation]
A long status-list TTL means a revoked agent keeps working until the cached copy expires. This is a security trade-off, not a performance knob — pick the lifetime from how fast you need revocation to take effect, and treat it as part of your threat model.
:::

## What revocation does not cover

- **Expiry is separate.** A credential past `validUntil` is rejected regardless of its status bit. Note that `validUntil` is optional — a credential issued without it ends only by revocation.
- **Revoking a parent revokes the branch.** Revoking a hop of a [grant](./delegation.md) revokes every hop below it.
- **Revoking a grant does not revoke the agent.** The agent's own credentials and its grants at other services are untouched.

## Seeing it run

[Use case 3 of the Travel Concierge demo](../examples/travel-concierge.md) revokes a live agent mid-session: the agent's next call is refused because the status-list bit is now set. The standalone revocation script is described under [Example Scripts](../examples/local-verification.md).
