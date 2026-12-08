---
id: trust-stack
title: The 5-Layer Trust Stack
sidebar_label: The 5-Layer Trust Stack
sidebar_position: 1
description: Identity, authority, enforcement, audit, and revocation — and why an identity library alone is not enough.
---

# The 5-Layer Trust Stack

HelixID is a **5-layer trust stack** for AI agents, not just an identity library. Each layer answers a different question, and skipping one leaves a gap the others cannot cover.

| Layer | What It Does | How |
| --- | --- | --- |
| **1. Identity** | Every agent gets a DID (Decentralized Identifier) bound to a cryptographic keypair | W3C DID (`did:web`) |
| **2. Authority** | Scoped credentials and grants that prove what an agent is allowed to do | W3C Verifiable Credentials with delegation chains |
| **3. Enforcement** | Runtime verification and authorization checks at execution boundaries | The MCP gate, verifying each request in-process |
| **4. Audit** | A record of issuance, consent, verification, authorization and action | The gate sends audit events by itself |
| **5. Revocation** | Decentralized revocation read as a static, cacheable document — no per-credential call to the issuer | Bitstring Status List |

## Who says what

An agent's identity and its permissions come from different places.

| What it is in HelixID | Where it comes from | Answers |
| --- | --- | --- |
| The agent's [DID](./dids-and-identity.md) | Created with the agent | *Who is this agent, and who stands behind it?* |
| The [agent credentials](./verifiable-credentials.md): one `AgentIdentityCredential` and one `CapabilityAttestationCredential` per scope | Issued when the agent is created, and published on its Entity Card | *What is the most this agent could ever be allowed to do?* |
| A [grant](./delegation.md) | Issued for one service, by the party the agent acts for | *What may it do here, and for whom?* |

A grant cannot say more than the agent's credentials attest. The service checks all of this against published records — DID documents, the agent's card and signed status lists — rather than asking the issuer about this particular request. That last detail is the whole [verification argument](./offline-verification.md).

Read the mechanics in [Who Issues What](./two-issuer-model.md).

## Layer 1 — Identity

Every agent gets a [DID](./dids-and-identity.md) bound to an Ed25519 keypair. The key is held in one of two ways. With a **Helix-held key**, the default for a new account, HelixID keeps the private key and signs when the agent asks. With its **own key**, the agent holds the private key and signs locally. See [Security Model](../security/security-model.md#key-custody).

Because a DID resolves to a public key without a shared secret, a verifier that has never met this agent can still check its signature.

## Layer 2 — Authority

Identity says *who*. Authority says *what they may do*. HelixID expresses authority as [W3C Verifiable Credentials](./verifiable-credentials.md).

Three things bound authority:

- **The agent's attestations**: one `CapabilityAttestationCredential` per scope. No grant can widen them.
- **The grant**: a signed delegation for one service. Its last hop names the actions the agent is allowed.
- **The service's catalog**: the scopes the service offers on its tools.

The effective scopes are what all three allow.

## Layer 3 — Enforcement

A credential nobody checks is decoration. Enforcement happens at the execution boundary, inside the [MCP gate](../integrations/mcp.md), before the tool runs.

The agent signs a proof for each request. The gate verifies it in the service's own process: it resolves the agent's DID document and Entity Card, then checks the proof, the attestations, the grant and revocation status. The HelixID API is not asked per call. The gate then checks the scopes the tool needs. See [Authorization & Scopes](./authorization-and-scopes.md).

## Layer 4 — Audit

Every step is recordable — issuance, consent, verification, the authorization decision, and the action that followed.

Refusals are recorded as clearly as approvals. An audit trail that only shows successes cannot answer "did anything try and fail?", which is usually the more interesting question. The gate sends audit events by itself; there is no audit set-up step. See [MCP Integration](../integrations/mcp.md#the-audit-trail).

## Layer 5 — Revocation

Revocation uses a [Bitstring Status List](./revocation.md): one gzip-compressed, base64url-encoded bitstring covering the credentials an issuer has signed. Revoking flips one bit.

This is deliberately a static shared document rather than a per-credential lookup. It is cacheable, it sits well on a CDN, and it does not tell the issuer which credential a verifier was curious about. The trade-off is cache staleness — the window between flipping the bit and every verifier noticing is a real operational parameter, covered in [Performance & Caching](../architecture/performance-and-caching.md).

## Why five and not one

Each layer fails differently, and each failure is one that an "identity library" alone would not catch:

- Identity without authority gives you an agent you can name but not constrain.
- Authority without enforcement gives you a credential nobody checks.
- Enforcement without audit gives you decisions you cannot reconstruct afterwards.
- All four without revocation gives you a compromised agent you cannot stop without rotating every key it ever touched — the exact failure mode API keys already have.
