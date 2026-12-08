---
id: two-issuer-model
title: Who Issues What
sidebar_label: Who Issues What
sidebar_position: 4
description: The parties behind an agent's authority — the account that signs the base visas capping its scopes, and the user or agent that signs the service visa saying what it may do at one service.
---

# Who Issues What

:::info[More than one party, on purpose]
An agent's authority does not come from one issuer. Its base visas (capability attestations, `CapabilityAttestationCredential`) and its service visa at a service (a grant, `DelegationCredential`) are separate credentials, signed by separate keys. Collapsing them into one issuer changes the security properties, not just the wording.
:::

| | Base visas | Service visas |
| --- | --- | --- |
| Credential types | One `CapabilityAttestationCredential` per scope | A signed delegation chain: a first service visa, and optionally further ones |
| Signed by | The account that controls the agent's DID | A user at consent, or an agent that hands work on |
| Says | What the agent may do at most, and how far it may hand work on | What the agent may do at one service, and for whom |
| When | When the agent is created, and whenever its account adds a scope | When a user approves at consent, or when an agent hands work on |
| Where it lives | On the agent's Entity Card (`card.json`) | Carried by the agent with each request |
| Valid at | Any service | Only the service it names |

The agent itself is its [passport](./dids-and-identity.md) (its DID). It has no identity credential.

A service visa can never widen what the agent's base visas allow, and the agent can never act for a user beyond what that user approved at that service.

## Why separate

A single issuer would have to answer questions that belong to different parties:

- *"Is this a real agent, and what may it ever do?"* — the agent's account knows this. It created the agent.
- *"Do I, the user, want this agent doing that at this service?"* — only the user can answer this.

Merging them would mean the party that created the agent effectively giving consent on the user's behalf, to services it has no relationship with. The split keeps the consent decision with the person who gives it. HelixID does not sign it either: the service visa is signed with a key HelixID keeps for that user at that one service, and only when the user presses Allow.

It also means a service does not have to accept a scope vocabulary from anyone else. The service owns its scope catalog.

## The agent's base visas

The agent's **base visas** say which scopes it may use, one credential per scope. They are signed by its account's DID: the `controller` named in the agent's DID document. Each one's revocation entry sits on the account's status list, which is signed with the account's key and hosted by the HelixID API. Each one also carries the agent's `maxDelegationDepth`.

A service chooses which base visa issuers it accepts with the verifier's `trustedIssuers` setting; the default accepts any.

They are published on the agent's Entity Card. See [Agent Credentials](./verifiable-credentials.md).

## Services

A service has its own DID, of the kind `services`:

```bash
curl -X POST "$HELIX_API_URL/v1/services" \
  -H "content-type: application/json" \
  -H "x-admin-api-key: $HELIX_ADMIN_API_KEY" \
  -d '{
    "name": "xyz-airways",
    "domain": "api.xyz-airways.example",
    "requiredScopes": ["flights.search", "flights.book"]
  }'
```

On a self-hosted server this needs the admin key; on the hosted service an account enrolls its services in the console. That DID is what agents name as the `audience` of every request proof, and it is the target every service visa for that service names.

## Service visas

Service visas form a signed chain. HelixID never signs the first one. A chain starts in one of two ways:

- **At user consent.** The user approves on HelixID's consent page, and the first service visa is signed with a key HelixID keeps for that user at that service.
- **With a hand-off an agent signs itself.** The agent signs a first service visa to another agent with its own key (`kyaos.handOff`). See [Delegation & Service Visas](./delegation.md#handing-work-to-another-agent).

Every service visa carries `onBehalfOf` (the issuer of the first one) and `issuerType` (`user` or `agent`), so a verifier knows who the chain acts for and who started it.

| Step | API |
| --- | --- |
| Add a service visa under a stored one | `POST /v1/grants/:id/hops` |
| Read the chain that ends at a service visa | `GET /v1/grants/:id/chain` |
| Revoke a service visa and every one below it | `DELETE /v1/grants/:id` |

Each further service visa may allow what its parent allows or less, never more.

### The consent flow

An agent wants to act for a user at a service the user has not yet approved it for:

1. The agent calls the service. It has a passport, so it sends a signed request proof, but it carries no service visa.
2. The service answers `needs_authorization`, with a link to its own login or consent page and a resume token.
3. The service signs its user in, then creates a consent request at HelixID (`POST /v1/consent/requests`, signed by the service) and sends the user to HelixID's consent page, `/consent/:id`, with a **consent pass**: a short token the service signs, valid for at most 120 seconds and usable once. HelixID runs no login for end users; the page opens only with that pass.
4. The page lists each requested scope as a checkbox, ticked to start with. The user can untick any of them. The user also picks how long to allow it: 5 minutes, 1 hour, 1 day, 7 days, 30 days, or the longest the service asked for. A fixed duration is offered only when it ends before the service's limit.
5. The user presses **Allow** (or **Decline**). HelixID signs **one** service visa with the user's key, for the scopes left ticked and the chosen duration. Its `issuerType` is `user`.
6. The agent fetches the service visa and retries with the resume token. The service verifies the new service visa and the call runs.
7. Later calls carry the service visa. The user is not asked again until it ends. A service visa is never renewed: when it ends, the user is asked again.

HelixID checks the request against the agent's base visas before any user sees it. A scope the agent holds no active base visa for is refused with `403 CONSENT_GRANT_SCOPE_NOT_ALLOWED`. (HelixID skips this check for an agent it did not onboard itself.)

A service can ask HelixID to reuse a live service visa (`reuseLiveGrant`). When this user already gave this agent a live service visa covering every requested scope, the request is approved at once and the user sees no page.

**Withdrawing.** The user withdraws consent at the service, or by telling the agent. Either one sends HelixID a withdrawal it signs (`POST /v1/consent/withdrawals`); no other signer is accepted. On the hosted service the account that owns the agent can also withdraw a service visa from the console. Withdrawal revokes the service visa and every one below it; the revocation is signed with the user's key.

A plain `401` is only for callers with no credential at all, or with a proof that does not verify.

## Rules the verifier enforces

These are design invariants, not configuration:

- **Effective scopes are an intersection.** The verified base visas ∩ the allowed action of the last service visa ∩ the service's catalog.
- **A service visa is for one service.** It names the service's DID as its target. A service visa for another service is refused.
- **A service visa never widens the agent's credentials.** The verifier intersects the service visas with the agent's base visas on every call.
- **A service visa never widens its parent.** A chain with a service visa that allows more than the one above it is refused.
- **A hand-off gives nothing its starter lacks.** An agent that starts a chain must hold every scope its first service visa hands on.
- **Each service visa is individually revocable.** Revoking one revokes every one below it. See [Revocation](./revocation.md).

## Acting without a service visa

An agent can also call a service on its own base visas, with no chain. This is **own authority**. The agent gets the scopes its base visas cover that are in the service's catalog. The gate's verifier allows it by default (`allowOwnAuthority: true`).

A tool that needs the user's consent sets `requireDelegation`. A call to that tool without a service visa is answered with `needs_authorization`. See [Authorization & Scopes](./authorization-and-scopes.md#acting-without-a-service-visa).

## Seeing it run

[Demo A — user consent across two services](../examples/consent-demo.md) shows the model end to end: two independent services, each with its own identity and its own consent. Booking a hotel prompts again after the airline was approved, because nothing the airline's service visa says carries over.
