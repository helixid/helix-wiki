---
id: why-not-just-use
title: Why Not Just Use OAuth / API Keys / Raw Ed25519
sidebar_label: Why Not Just Use...
sidebar_position: 1
description: Honest comparisons — where OAuth, API keys, and raw signing are the right answer, and where they structurally cannot help.
---

# Why Not Just Use...

:::note[HelixID is complementary to OAuth, not a replacement for it]
Inside one organization, OAuth and your identity provider work well — keep using them. HelixID takes over when an agent crosses into a service owned by someone else: cross-org trust, delegation chains, and auditable credentials. Neither replaces the other, and any copy implying otherwise is overselling.

The two also coexist on one server: [`@helixid/mcp-middleware`](../integrations/mcp.md) accepts HelixID agents and standard OAuth bearer tokens side by side.
:::

## "Our identity provider already gives agents an identity"

It does, and inside your own company that is the right tool. Directory-based agent identity works where every check goes back to your own directory.

It does not travel. When your agent calls a partner's API, the partner cannot check your directory, and you would not want every partner to hold an account in it. What an agent needs at that boundary is a passport (its DID) and a service visa (a grant, `DelegationCredential`): an identity issued once that any service can check from published keys, and a permission for that one service, given by the user it acts for.

| | Directory identity, OAuth inside one tenant | Passport + service visa (HelixID) |
| --- | --- | --- |
| Who can verify it | Services registered with the same identity provider | Any service, from the agent's public DID document and Entity Card |
| Crossing to another company | Federation set up between the two, per pair | No federation; the service decides which issuers it accepts |
| Who gives access at the destination | The caller's identity provider, by policy | The user, for that one service, in a service visa signed with the user's key |
| Checking a request | Token issued or introspected by the caller's provider | Signature checks against static documents |

## "OAuth/JWT already does this"

OAuth authenticates **users to services**. It was not designed for autonomous agents that spawn sub-agents, cross organizational boundaries, and need delegation chains that a third party can verify without calling back to the issuer.

JWT claims are custom per system — there's no standard way for Service C to verify that Agent B was delegated authority from Agent A by Organization X without calling Organization X's token server. A HelixID request carries its own proof and its chain: verifying it needs each signer's public key and its revocation bitstring — published documents a verifier can cache and revalidate — never a live call to the issuer asking whether this request should go through.

### Where each one actually wins

| Scenario | OAuth | HelixID |
| --- | --- | --- |
| Simple internal API call, no delegation, cached token | **Use OAuth** — it is faster and simpler | Added complexity for no benefit |
| Cross-org call with no prior integration | Requires bilateral federation setup | Portable credential, verified from the issuer's static documents |
| Multi-hop delegation chain | A token exchange with the issuer per hop | One request carries the whole chain; each service visa is a signature check |
| Revocation | Rotate, or introspect on every call | One bit in a cacheable shared bitstring |
| Auditability across org boundaries | Separate logs on each side | A signed chain either side can verify |

The honest summary: **HelixID's advantage is in cross-organization calls and delegation chains, not in single-org calls.** OAuth is faster for simple single-org, no-delegation cases. Position it as "use OAuth for internal APIs — it's perfect there; add HelixID for cross-org APIs and delegation chains."

### On "no pre-wiring needed"

A more precise claim than it is sometimes given: HelixID enables identity proof *without pre-wired bilateral federation*. It does not eliminate the need for organizations to trust each other. It shifts that trust from **infrastructure** (metadata exchange, certificate swapping) to **policy** (the issuers each service chooses to accept). Org A and Org B still have to decide to trust each other — they just don't have to build a pipe first. See [Self-Hosted vs Cloud](../self-hosting/self-hosted-vs-cloud.md#the-trust-model-question-a-hosted-service-would-answer).

## "API keys + RBAC is fine"

For single-tenant, human-supervised agents calling known APIs — sure.

When agents autonomously discover and invoke services across organizations, API keys require bilateral key exchange and RBAC requires a shared permission model. Neither exists in cross-org agent-to-agent scenarios. HelixID provides portable authority that works without prior integration.

The other failure is revocation. An API key is a shared secret held by every service it was ever given to, so revoking a compromised agent means rotating keys everywhere it touched — and every one of those rotations is an outage risk for something unrelated. Revoking a HelixID credential flips one bit, and the agent's other credentials keep working.

## "Ed25519 signing is simpler"

It is simpler, and it proves something narrower.

Ed25519 proves **"this key signed this payload."** HelixID proves **"Organization X attests that Agent Y has Authority Z, verified by anyone, revocable at any time, with a full delegation chain."**

Simple signing gives you cryptographic proof of *origin*. Verifiable credentials give you cryptographic proof of *delegated authority*. These are fundamentally different properties, and the gap between them is exactly where agent authorization lives: a signature tells a verifier who is calling, never what they were permitted to do or whether that permission still stands.

If both parties already share a trust context and no delegation is involved, raw signing is a reasonable choice.

## "Verified ≠ Trusted"

Correct. Verification is necessary but not sufficient.

A perfectly valid credential can still be the wrong credential for the action being attempted, and a genuine signature from an issuer you have no reason to trust is worth nothing. HelixID combines identity, credentialed authority, verification at runtime, audit evidence, and revocation controls so trust decisions can be made from cryptographic proof instead of shared secrets — but *whose* proof you accept remains a policy decision you own.

See [Authorization & Scopes](../concepts/authorization-and-scopes.md) for the enforcement side of this.
