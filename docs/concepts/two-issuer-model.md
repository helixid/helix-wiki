---
id: two-issuer-model
title: Who Issues What
sidebar_label: Who Issues What
sidebar_position: 4
description: The parties behind an agent's authority — the account that issues its identity, the attestations that cap its scopes, and the grant that says what it may do at one service.
---

# Who Issues What

:::info[More than one party, on purpose]
An agent's authority does not come from one issuer. Its identity, its attested scopes and its grant at a service are separate credentials, signed by separate keys. Collapsing them into one issuer changes the security properties, not just the wording.
:::

| | Agent credentials | Grant |
| --- | --- | --- |
| Credential types | One `AgentIdentityCredential`, and one `CapabilityAttestationCredential` per scope | A signed delegation chain: a root hop, and optionally further hops |
| Says | Who the agent is, and what it may do at most | What the agent may do at one service, and for whom |
| When | Once, when the agent is created | When the party the agent acts for approves it |
| Where it lives | On the agent's Entity Card (`card.json`) | Carried by the agent with each request |
| Valid at | Any service | Only the service it names |

A grant can never widen what the agent's credentials attest, and the agent can never act for a user beyond what that user approved at that service.

## Why separate

A single issuer would have to answer questions that belong to different parties:

- *"Is this a real agent, and what class of thing is it?"* — the agent's account knows this. It created the agent.
- *"Do I, the user, want this agent doing that at this service?"* — only the user can answer this.

Merging them would mean the party that created the agent effectively granting consent on the user's behalf, to services it has no relationship with. The split keeps the consent decision with the person who gives it.

It also means a service does not have to accept a scope vocabulary from anyone else. The service owns its scope catalog.

## The agent's credentials

The agent's **identity credential** is issued by its account's DID: the `controller` named in the agent's DID document. It is not issued by HelixID. Its revocation entry sits on the account's status list, which is signed with the account's key and hosted by the HelixID API.

The agent's **attestations** say which scopes it may use, one credential per scope. A service chooses which attestation issuers it accepts with the verifier's `trustedIssuers` setting; the default accepts any.

Both are published on the agent's Entity Card. See [Agent Credentials](./verifiable-credentials.md).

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

That DID is what agents name as the `audience` of every request proof, and it is the target every grant for that service names.

## Grants

A grant is a chain of signed hops.

| Step | API |
| --- | --- |
| Issue the root hop | `POST /v1/grants` |
| Delegate further, under an existing hop | `POST /v1/grants/:id/hops` |
| Read the chain that ends at a hop | `GET /v1/grants/:id/chain` |
| Revoke a hop and every hop below it | `DELETE /v1/grants/:id` |

The root hop names who issues it, the agent it is for, the service it is for, and the actions it allows. It is issued by the party the agent acts for: the account that owns the agent, or the user who gave consent. Each further hop may allow what its parent allows or less, never more.

### The consent flow

An agent wants to act for a user at a service the user has not yet approved it for:

1. The agent calls the service. It has a DID, so it sends a signed request proof, but it carries no grant.
2. The service answers `needs_authorization`, with a consent link and a resume token.
3. The user opens the link and approves.
4. The agent retries with the resume token. The service verifies the new grant and the call runs.
5. Later calls carry the grant. The user is not asked again.

A plain `401` is only for callers with no DID at all.

## Rules the verifier enforces

These are design invariants, not configuration:

- **Effective scopes are an intersection.** The verified attestations ∩ the allowed action of the grant's last hop ∩ the service's catalog.
- **A grant is for one service.** It names the service's DID as its target. A grant for another service is refused.
- **A grant never widens the agent's credentials.** The verifier intersects the grant with the agent's attestations on every call.
- **A hop never widens its parent.** A chain with a hop that allows more than the hop above it is refused.
- **Each hop is individually revocable.** Revoking a hop revokes every hop below it. See [Revocation](./revocation.md).

## Acting without a grant

An agent can also call a service on its own attestations, with no chain. This is **own authority**. The agent gets the scopes it is attested for that are in the service's catalog.

A tool that needs the user's consent sets `requireDelegation`. A call to that tool without a grant is answered with `needs_authorization`.

## Seeing it run

[Demo A — user consent across two services](../examples/consent-demo.md) shows the model end to end: two independent services, each with its own identity and its own consent. Booking a hotel prompts again after the airline was approved, because nothing the airline's grant says carries over.
