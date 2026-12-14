---
id: self-hosted-vs-cloud
title: Self-Hosted vs Cloud
sidebar_label: Self-Hosted vs Cloud
sidebar_position: 1
description: What the open-source server covers, what running it involves, and what the hosted HelixID service adds.
---

# Self-Hosted vs Cloud

HelixID runs in two forms, both built on [`@helixid/core`](../sdk/core.md):

- **The open-source server**, [`helixid`](https://github.com/helixid/helixid), which you run on infrastructure you control, under Apache 2.0. Nothing in it requires an account with anyone.
- **The hosted service**, with its API at `https://api.helixid.dev` and its console at [app.helixid.dev](https://app.helixid.dev). It runs the same core, serves most of its routes, and adds accounts on top.

## What the open-source server covers

- **DID methods**: `did:web` (default), `did:key` (local), and `did:hedera` (optional, via [`@helixid/did-hedera`](../sdk/did-hedera.md))
- **Agents that hold their own key.** `helix init` generates the key on the agent's host and registers only the public key. The server serves the agent's DID document and Entity Card, or you publish them on your own domain. The server holds no agent keys: a request for a Helix-held key is refused.
- **Base visas** (capability attestations, `CapabilityAttestationCredential`): one per scope, each carrying the agent's delegation depth limit (0–5), listed on the agent's Entity Card. An agent has no identity credential: it is its passport (its DID), its base visas, and the service visas (grants, `DelegationCredential`) given to it.
- **Per-request proofs**, verified in the service's own process, including delegation chains
- **User consent.** A tool that needs consent answers `needs_authorization` with a link. The service signs its user in and sends them to the server's consent page, where they pick how long to allow and can untick scopes. The service visa is signed with the user's own key and is never renewed.
- **Hand-offs.** An agent passes part of its authority to another agent by signing a service visa itself; the server keeps a copy. Each service visa is revocable with everything below it.
- **Revocation**, with Bitstring Status Lists and revocation signals (server-sent events and webhooks)
- **The MCP gate**: HelixID agents and standard OAuth bearer tokens on the same server, per-tool scopes, audit
- **LangChain/LangGraph and CrewAI** adapters, in TypeScript and Python
- **An audit recorder** that keeps a signed, chained ledger of every issuance, consent, verification and authorization decision
- **"Make discoverable"**: an agent can be listed in the Helix agent registry. Because the server holds no agent key, the agent's holder registers it with the SDK.
- **The Operator Console**: agents, onboarding, and the audit trail. See [Operator Console](./console.md).

## What running it yourself involves

The smallest runtime needs **no external infrastructure** beyond the API process: SQLite storage and an in-process memory cache. Postgres and a Redis second-level cache are available when you outgrow that. See [Environment & Configuration](./configuration.md).

```bash
git clone https://github.com/helixid/helixid.git
cd helixid
docker compose -f docker-compose.local.yml up --build helix-api
```

Running from source is covered in [Installation & Modes](../get-started/installation-and-modes.md#running-the-server).

You are responsible for:

| Concern | Why it's yours |
| --- | --- |
| **The issuer signing key** | It signs the base visas of every agent you onboard. It is the trust anchor for your domain. Use a KMS, an HSM, or at minimum encrypted-at-rest storage with IAM-scoped access. |
| **The key-encryption keys** (`HELIX_KEY_STORE_KEK`, `HOSTED_KEY_ENCRYPTION_KEY`) | The users' consent keys, which sign each service visa, are encrypted under the first; keys from the older enrollment-token onboarding under the second. Lose one and those keys are unreadable; leak it with the database and they can be used. Agents that hold their own key are not affected. |
| **The admin key** | It authorizes creating agents and services, giving them scopes, revoking, and reading the audit log. Keep it in your backends, never in an agent. |
| **Network exposure** | Some routes check no key, among them `POST /v1/enrollment-tokens`, which anyone can use to mint an enrollment token. Put the API behind your own gateway and expose only what callers need. |
| **Serving `/.well-known/did.json`** | With `did:web`, your domain *is* the trust root. Its TLS and DNS are part of your security model. |
| **Hosting the status lists** | Verifiers read them to check revocation. If they are unreachable, revocation checks fail. |
| **Cache TTLs** | They bound how long a revoked credential keeps working. See [Performance & Caching](../architecture/performance-and-caching.md). |
| **Storage** | SQLite fits a single-process deployment and local work. Use Postgres for anything with more than one instance or real write concurrency. |
| **Audit retention** | Treat audit logs as append-only evidence, and do not rely on a single datastore as the sole trail. |

## What the hosted service adds

The hosted service at `api.helixid.dev` runs the same core and adds:

- **Helix-held keys, by default.** A new agent or service gets a key Helix generates and keeps, with its DID document and card served by Helix; the agent signs by asking Helix. An own key, generated with `helix init`, is still an option, and it is the conformant choice: an agent with a Helix-held key is labelled `custody: helix` and kept out of every conformance claim. Verifiers accept its proofs either way. Each account sets its own default.
- **Accounts.** Sign-up with email and password or Google, and email verification: nothing works until the email is verified.
- **API keys per agent or per service.** Each key belongs to one agent or one service and acts only for it. There is no admin key and no account-wide key.
- **The hosted console** at [app.helixid.dev](https://app.helixid.dev): Get started, Agents, Registry, Services, Connections, Audit, and API keys. Accounts with the **operator** role also see an Operator page, where they manage connectors and account roles.
- **Connections.** HelixID brokers an agent's access to a user's account at another service, such as a GitHub repository, and checks the agent's base visas on every exchange. The agent's owner adds a connector, such as GitHub, to the agent on its page in the console, which gives it those base visas. Revoking an agent, or removing the connector, also ends its connections there at once. See [Connections](../concepts/connections.md).
- **The Helix agent registry.** "Make discoverable" is on by default when an agent is created, and Helix registers the agent itself when it holds the key. Being listed gates no access. There is no split between public and private agents, and there is no service registry.

Nothing in the self-hosted stack depends on the hosted service, and the open-source path is not a limited edition of a paid product. Agents onboarded on a self-hosted server and agents onboarded on the hosted service verify the same way.

## The trust-model question a hosted service would answer

Self-hosting solves your own infrastructure. It does not, by itself, solve **which other organizations' credentials you accept**.

HelixID removes the need for *bilateral federation agreements* (metadata exchange, certificate swapping) but it does not remove the trust decision itself. It converts it into a policy question: "should I accept credentials from Org A?"

| Model | Trust decision | Setup | Scaling |
| --- | --- | --- | --- |
| **Open** | Accept any issuer | Zero | O(1), high risk |
| **Decentralized** | Each org maintains its own allowlist | Medium | O(N) per org's list |
| **Centralized registry** | Query a shared trust registry | Low | O(1) |

Today, deployments use the first two. Each verifier decides which issuer DIDs it trusts.

By default the verifier accepts base visas from any issuer (`trustedIssuers: '*'`): it proves a credential was signed by the issuer it names. A service narrows that with the verifier's `trustedIssuers` setting, a list of the issuer DIDs it accepts.

The Helix agent registry is not a trust registry: it helps people find agents and decides nothing about trust. A shared registry that vets issuers does not exist yet. See the [roadmap](../roadmap.md).

## Next

- [Environment & Configuration](./configuration.md): every variable
- [Security Model](../security/security-model.md): what to get right in production
