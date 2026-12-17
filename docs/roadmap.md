---
id: roadmap
title: Roadmap
sidebar_label: Roadmap
sidebar_position: 99
description: What has shipped, what is planned, and what is deliberately parked.
---

# Roadmap

<span className="helix-badge helix-badge--shipped">Shipped</span> is available in the current release. <span className="helix-badge helix-badge--progress">In progress</span> is being built but is not released. <span className="helix-badge helix-badge--planned">Planned</span> is intended but not started. <span className="helix-badge helix-badge--parked">Parked</span> is valid scope that has been deliberately deferred, with a recorded reason.

:::warning[Nothing on this page that is unchecked is available]
Unchecked items are not partially available, not behind a flag, and not in a preview. If a page in these docs describes a capability, it ships; if it appears here unchecked, it does not.
:::

Packages are versioned independently. Security patches are provided for the latest release of each.

| Package | Current release |
| --- | --- |
| `@helixid/core` (npm) | 6.0.1 |
| `@helixid/sdk-js` (npm) | 3.2.0 |
| `@helixid/mcp-middleware` (npm) | 3.0.0 |
| `@helixid/mcp-server` (npm) | 0.2.5 |
| `@helixid/langchain` (npm) | 1.0.2 |
| `@helixid/cli` (npm) | 0.5.1 |
| `@helixid/did-hedera` (npm) | 0.2.2 |
| `helixid-sdk-py` (PyPI) | 5.0.0 |

*Versions as of December 2026. The registries are authoritative.*

## Phase 1 — Foundation

- [x] Architecture decisions — DLT-agnostic core, VCs vs. simple signing, latency analysis
- [x] `@helixid/core` — the API layer: issuance, verification, revocation, key custody, audit
- [x] `@helixid/sdk-js` — signers, the request proof, the verifier, the API client
- [x] `@helixid/langchain` — LangChain / LangGraph tool wrapper
- [x] `@helixid/cli` — operator CLI
- [x] `did:key` local mode
- [x] `did:web` mode (default), with per-agent and per-service DID documents
- [x] W3C Bitstring Status List revocation
- [x] Operator Console — agents, onboarding, audit trail
- [x] Agent credentials — no identity credential: an agent is its passport (its DID), one base visa (a capability attestation, `CapabilityAttestationCredential`) per scope signed by its account (each carrying its `maxDelegationDepth`, 0–5), and the service visas (grants, `DelegationCredential`) given to it. Its capabilities are listed on its Entity Card.
- [x] Service visas — a chain of signed service visas per service, with agent-to-agent delegation and chain verification. Helix never signs the first service visa: a chain starts at user consent, or with a hand-off the agent signs itself (`kyaos.handOff()`).
- [x] User consent — a tool that needs it answers `needs_authorization`; the service signs its user in and sends them to Helix's consent page, where the user picks a duration and can untick scopes. One service visa per consent, signed with the user's key, never renewed. Scopes the agent holds no base visa for are refused.
- [x] Revoking an agent — its base visas, every service visa it issued, and its DID, in one call
- [x] **Key custody as a choice** — a Helix-held key with Helix hosting (the default on the hosted service), or the agent's own key (the conformant choice, and the only one on the open-source server)
- [x] **Per-request proofs** — every call carries a KYA-OS request proof in its MCP `_meta`, signed by the agent and verified in the service's own process. Verifiable Presentations are removed.

### `did:hedera` anchored mode

- [x] `@helixid/did-hedera` resolver — read DID documents from a public mirror node
- [ ] <span className="helix-badge helix-badge--progress">In progress</span> Issuer-side `DID_METHOD=hedera` — `POST /v1/dids` and the legacy token onboarding anchor on Hedera; agents and services created with a custody choice (`POST /v1/agents`, the console) get a `did:web`. See [`@helixid/did-hedera`](./sdk/did-hedera.md).

### Policy engine

- [ ] <span className="helix-badge helix-badge--parked">Parked</span> OPA integration and a base Rego policy library

Parked because the core trust path is already enforced in code — the request proof, credential signatures, expiry, revocation, service binding, and delegation constraints. OPA is a business-policy layer, not a crypto/trust layer, so it can wait for clearer service-owner policy requirements rather than bringing sidecar operations, policy authoring, and failure-mode design forward before they are needed. Constraints already agreed for when it lands are in [Authorization & Scopes](./concepts/authorization-and-scopes.md#policy-engines).

### JSON-LD context hosting

- [ ] <span className="helix-badge helix-badge--parked">Parked</span> Host the HelixID JSON-LD context and define its Helix-specific terms

Issued VCs reference a HelixID-specific context that is not yet hosted. Verification uses local canonical JSON signing and does not fetch it, so local and self-hosted flows work — but this must be resolved before HelixID can claim full public JSON-LD/VC ecosystem interoperability. See [Verifiable Credentials](./concepts/verifiable-credentials.md#json-ld-context).

## Phase 2 — Framework Integrations & Scale

- [x] **Repository split** — the SDKs and the console live in `helix-sdk-js`, `helix-sdk-py` and `helix-console`; the API layer lives in `helix-core`. See [Project Structure](./get-started/project-structure.md).
- [x] **Server consolidated into `helixid/helixid`** — the self-hosted server you run, with `@helixid/core` as a dependency.
- [x] **Demo applications migrated** — the consent and travel-concierge demos and the verifier scripts are in [`helixid/examples`](./examples/overview.md).
- [x] **Packages republished after the split** — `@helixid/mcp` became `@helixid/mcp-middleware` and `@helixid/mcp-server`; `@helixid/core` is on npm. The consent widget, `@helixid/widget`, has since been removed: consent runs on Helix's consent page.
- [x] **Python SDK** — [`helixid-sdk-py`](./sdk/sdk-py.md) on PyPI, mirroring the JS/TS surface. Shared golden-vector fixtures keep the two SDKs' behaviour identical.
- [x] **CrewAI integration** — [`helix_crewai`](./integrations/crewai.md), shipped inside `helixid-sdk-py`.
- [x] **The MCP gate** — HelixID agents and OAuth 2.1 bearer tokens on one server, per-tool scopes, RFC 9728 protected-resource metadata, audit of every decision, sent by the gate itself. See [MCP](./integrations/mcp.md).
- [x] **Single-use request proofs** — a proof is bound to one request and one service, and its nonce is accepted once.
- [x] **The agent registry** — one HelixID agent registry. "Make discoverable" is on by default and gates no access.
- [x] **Postgres storage and Redis second-level cache** in `@helixid/core`, alongside SQLite and the in-process cache.
- [ ] <span className="helix-badge helix-badge--planned">Planned</span> `@helixid/n8n` — n8n node
- [ ] <span className="helix-badge helix-badge--planned">Planned</span> Trust registry v1 — shared issuer vetting, so accepting a new organization's credentials is an O(1) lookup rather than a per-org allowlist entry

## Phase 3 — Enterprise & Advanced

- [x] **HelixID Cloud** — the hosted service: API at `https://api.helixid.dev`, console at `https://app.helixid.dev`. Accounts with email verification, Helix-held or own keys, services, consent, API keys tied to one agent or service, the audit log, and an operator role. There is no billing.
- [x] **Connections** on the hosted service — Helix links an agent to a user's GitHub account through Helix's GitHub App, with per-repository scopes for code, pull requests, issues, CI results and workflow files, and narrows a fresh installation token on every exchange. Owners add connectors such as GitHub to each agent in the console; the JavaScript and Python SDKs (`kyaos.connections`) and the `helix connect` command use them. See [Connections](./concepts/connections.md).
- [ ] <span className="helix-badge helix-badge--planned">Planned</span> Hosted trust registry, on top of HelixID Cloud
- [ ] <span className="helix-badge helix-badge--planned">Planned</span> ZKP selective disclosure (ZK-SD-VCs) — prove a credential attribute without revealing every field. The architecture is designed to accommodate this; the implementation is a later phase.
- [ ] <span className="helix-badge helix-badge--planned">Planned</span> ABAC policy engine
- [ ] <span className="helix-badge helix-badge--planned">Planned</span> Credential monetization primitives
- [ ] <span className="helix-badge helix-badge--planned">Planned</span> Kubernetes admission controller

Nothing in the self-hosted stack depends on HelixID Cloud. The open-source path is not a limited edition of a paid product — see [Self-Hosted vs Cloud](./self-hosting/self-hosted-vs-cloud.md).

## How this list is maintained

Parked items keep their reasoning and acceptance criteria written down, so that picking one up later does not mean re-deriving the constraints. Architectural decisions are summarised in [Design Decisions](./architecture/design-decisions.md); each package's `CHANGELOG.md` records what shipped in which release.

Requests and discussion: [GitHub Discussions](https://github.com/helixid/helixid/discussions).
