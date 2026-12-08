---
id: key-compromise-and-safe-harbor
title: Key Compromise & Safe Harbor
sidebar_label: Key Compromise & Safe Harbor
sidebar_position: 3
description: How to report a suspected key compromise, and the authorization terms for good-faith security research.
---

# Key Compromise & Safe Harbor

## Key compromise

If you suspect that a HelixID release signing key, a maintainer's signing key, or a published DID's keypair under DgVerse's control is compromised, treat it as a **critical-severity report**.

Flag it in the subject line as:

```
[KEY COMPROMISE]
```

These are prioritized above all other reports. Send to `hello@dgverse.in` — see [Reporting a Vulnerability](./reporting-a-vulnerability.md) for channels.

### Why this is the top-priority category

A compromised issuer key is not one bad credential — it is the ability to mint valid credentials for an entire trust domain, indistinguishable from legitimate ones. Every verifier that trusts that issuer accepts them, and rotating the key invalidates every credential the issuer has ever signed.

### If your own issuer key is compromised

This is your deployment's incident, not a HelixID vulnerability, but the mechanics are worth knowing in advance:

1. **Rotate the key** and republish the DID document. For an agent or service key, `POST /v1/<agents|services|owners>/:did/keys/rotate` keeps both keys in the DID document for an overlap (`KEY_ROTATION_OVERLAP_SECONDS`, 24 hours by default); `keys/revoke` retires a key at once, and an ancestor issuer of the agent's delegations may also revoke it. The verifier's default resolver keeps no copy of a DID document, so it reads the new one at its next resolution. Anything that honours HTTP caching may serve the old document until it expires: 300 seconds for documents Helix hosts, 3600 seconds for the Helix issuer's `/.well-known/did.json`.
2. **Revoke affected credentials.** `POST /v1/revocations` and `DELETE /v1/grants/:id` revoke a credential and every [service visa](../concepts/delegation.md) (a delegation link, `DelegationCredential`) below it; `POST /v1/vcs/:vcId/revoke` revokes one credential only. Revoking an agent (`POST /v1/agents/:did/revoke`) revokes its base visas (capability attestations), every service visa it issued, and its DID.
3. **Expect a staleness window.** A verifier's status cache keeps a list for up to 300 seconds by default (60 for high-privilege scopes), unless a revocation signal clears it; tools that require `L3` read the list live. This is the trade-off documented in [Performance & Caching](../architecture/performance-and-caching.md) — cache TTLs are the dial that bounds it.
4. **Check the audit log.** `GET /v1/audit-log` shows what was verified and accepted during the exposure window, including refusals.

Keeping the issuer key in a KMS or HSM is what makes step 1 survivable. See the [Security Model](./security-model.md#key-custody).

## Safe harbor

Security research and vulnerability disclosure conducted consistent with the [security policy](./reporting-a-vulnerability.md) is considered **authorized conduct**. DgVerse will not initiate or cooperate with legal action against researchers for good-faith security research that accidentally violates that policy, including:

- Accessing data that is not your own — only to the minimum extent necessary to demonstrate the vulnerability, and not copying, exfiltrating, or retaining it beyond what the report requires
- Temporarily disrupting a **test** deployment, provided production systems and other users are not affected
- Reverse engineering, probing, or scanning HelixID binaries, packages, and source code

### Not covered by safe harbor

These remain prohibited:

- Attacking production infrastructure operated by DgVerse **or by third parties running HelixID**
- Accessing, modifying, or destroying data belonging to other users
- Publicly disclosing vulnerabilities before coordinated disclosure
- Social engineering, phishing, or physical attacks against DgVerse personnel or partners
- Violating any applicable law

:::tip[When in doubt, ask first]
If you are uncertain whether a specific test activity is authorized, email `hello@dgverse.in` before you run it and you'll get a clarification in writing. That is always cheaper than finding out afterwards.
:::
