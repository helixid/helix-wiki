---
id: dids-and-identity
title: DIDs & Identity
sidebar_label: DIDs & Identity
sidebar_position: 2
description: How HelixID identifies agents, services and accounts with did:web, where the documents live, and how keys are held.
---

# DIDs & Identity

A **Decentralized Identifier (DID)** is an identifier that resolves to a document containing public keys and service endpoints, without a central registrar holding the mapping. HelixID uses [W3C DID Core 1.0](https://www.w3.org/TR/did-core/).

For HelixID the important property is this: a verifier that has never met an agent can obtain that agent's public key and check its signature, without a shared secret and without a bilateral integration.

An agent's DID is its **passport**: the public identifier that names the agent and holds the key it signs with. Only agents have passports; an account's or a service's DID is just a DID.

Every agent DID is bound to an Ed25519 keypair. The passport says who the agent is, and its DID document names the account that stands behind it.

## `did:web`

HelixID identifies agents, services and accounts with `did:web`. A DID that HelixID hosts has this shape:

```
did:web:<domain>:<kind>:<random hex>
```

`<kind>` is `accounts`, `agents` or `services`, and the hex part is 128 random bits.

| Identity | DID | Document |
| --- | --- | --- |
| Account | `did:web:<domain>:accounts:<hex>` | `https://<domain>/accounts/<hex>/did.json` |
| Agent | `did:web:<domain>:agents:<hex>` | `https://<domain>/agents/<hex>/did.json` |
| Service | `did:web:<domain>:services:<hex>` | `https://<domain>/services/<hex>/did.json` |

On the hosted service the domain is `api.helixid.dev`. A self-hosted server uses its own domain, set with `DID_DOMAIN` (the host, with its port when it has one):

```bash
DID_METHOD=web
DID_DOMAIN=id.example.com
```

An agent or service whose DID document you serve yourself uses a `did:web` on your own domain instead. The server's own issuer DID is the bare `did:web:<DID_DOMAIN>`.

A verifier that meets one of these agents for the first time learns from the DID alone which domain to ask for the public key. No account, shared secret or prior exchange with that domain is needed. The document is the same on every fetch until the key changes, so this is a static-document read rather than a question about any particular request.

### The controller

An agent's DID document names a top-level `controller`: the DID of the account that stands behind the agent. That DID signs the agent's [base visas](./verifiable-credentials.md#who-signs-the-base-visas) (capability attestations, `CapabilityAttestationCredential`), one per scope, and keeps their revocation entries on its own status list.

On the hosted service the controller is the account's own DID, so HelixID's issuer key signs none of an account's base visas. The open-source server has no accounts: there the controller of every agent is the server's issuer DID from the environment, `HELIX_ISSUER_DID`, with its key in `HELIX_SIGNING_KEY`.

An agent has no identity credential. Its passport, its base visas and the service visas (grants, `DelegationCredential`) given to it are all there is.

### The Entity Card

Next to the DID document sits the agent's **Entity Card**, `card.json`. The DID document points to it with a service entry of type `KyaOsEntityCard`. A card HelixID serves carries:

| Member | What it is |
| --- | --- |
| `id`, `entityType`, `name` | The agent's DID, `agent`, and its name |
| `kid`, `publicKeyJwk` | The DID document's first assertion key |
| `capabilities` | One entry per scope, each holding the agent's active base visas for it |
| `didDocument` | The URL of the DID document |
| `proofProfile` | The per-request proof profile, `org.kya-os/proof.v1` |

A card never carries a proof or a conformance level: a verifier works the level out itself. A card HelixID serves has no `revocation` entry of its own either. A revoked agent's base visas are revoked and its DID is deactivated, so its `did.json` and `card.json` answer `410`.

A service reads the card when it verifies a call. Cards and DID documents HelixID hosts are served with `Cache-Control: public, max-age=300`.

## Who holds the key

An agent makes two separate choices: who holds its private key (key custody), and who serves its passport's DID document and card (DID hosting). Any combination is allowed: a Helix-held key can sit behind a DID on your own domain, and an own key behind a DID HelixID serves.

**Key custody**

| | Helix-held key | Own key |
| --- | --- | --- |
| Private key | Kept by HelixID | Kept by the agent |
| Signing | The agent asks HelixID: `POST /v1/agents/{did}/sign`, through `HelixCustodialSigner` | Local, through `EnvSigner` |
| Where | The hosted service | The hosted service and the open-source server |

**DID hosting**

| | Helix hosting | Your own domain |
| --- | --- | --- |
| DID | A `did:web` under the HelixID domain | A `did:web` on your domain |
| DID document and card | Served by HelixID. The agent is active at once. | Published by you on your domain. HelixID activates the agent once both resolve and list the registered key: it checks by itself, or when you click **Check now** in the console. See [Hosting the documents on your own domain](../sdk/cli.md#hosting-the-documents-on-your-own-domain). |

An account can set its defaults for both (`defaultKeyCustody` and `defaultDidHosting`), and each agent can choose differently when it is created. With no account setting, a new agent gets a Helix-held key on Helix hosting. The open-source server holds no agent keys: its default is the agent's own key on Helix hosting. It refuses `keyCustody: 'helix'` and every `/sign` call with `400 CUSTODY_HELIX_UNAVAILABLE`, and its agents run `helix init` with their own key.

A verifier treats every combination the same way: it checks a signature against the key in the DID document. See [Choosing key custody](../get-started/installation-and-modes.md#choosing-key-custody) and the [Security Model](../security/security-model.md#key-custody) for the trade-off.

## Users

The users an agent acts for need no `did:web` and no account at HelixID. When a user gives consent, HelixID signs the service visa with a `did:key` it keeps for that user at that one service (one key per service DID and service user id). The service never holds that key. Once every service visa a user key signed has ended, the key is shredded.

## Other DID methods

The server's `DID_METHOD` setting (default `web`) also accepts `key` and `hedera`. It decides what kind of DID the `/v1/dids` routes and the legacy enrolment routes create.

- **`did:key`** encodes the public key in the identifier itself, so there is nothing to fetch. It cannot express key rotation, service endpoints or deactivation.
- **`did:hedera`** reads the DID document from a public Hedera mirror node. It needs the optional [`@helixid/did-hedera`](../sdk/did-hedera.md) package.

## DID lifecycle

Agent and service DIDs are created for you when the agent or service is created. The DID routes below manage DIDs directly:

| Step | API | SDK |
| --- | --- | --- |
| Create DID | `POST /v1/dids` | `HelixClient.createDID()` |
| Resolve DID | `GET /v1/dids/:did` | `HelixClient.resolveDID()` |
| Add service endpoint | `POST /v1/dids/:did/services` | `HelixClient.addServiceEndpoint()` |
| Remove service endpoint | `DELETE /v1/dids/:did/services/:endpointId` | `HelixClient.removeServiceEndpoint()` |
| Deactivate DID | `POST /v1/dids/:did/deactivate` | `HelixClient.deactivateDID()` |

Every write must be authorized by the server, and a server that configures no authorization for these routes refuses all of them with `403 ADMIN_AUTH_REQUIRED`. The open-source server registers them with none, so there they are read-only. Deactivation is permanent — a deactivated DID resolves with `410`. Service endpoints must use HTTPS. Full request shapes are in the [HTTP API reference](../sdk/http-api.md).

`helix did create` in the CLI is separate: it makes an issuer DID and key locally, in an encrypted wallet file, without calling the API.

## Identity is not authority

A DID proves *who signed*. It says nothing about what that signer may do — that is the job of [base visas](./verifiable-credentials.md) and [service visas](./delegation.md). Conflating the two is the mistake that makes raw Ed25519 signing look like a sufficient substitute for HelixID; see [Why not just use raw Ed25519?](../comparisons/why-not-just-use.md#ed25519-signing-is-simpler).
