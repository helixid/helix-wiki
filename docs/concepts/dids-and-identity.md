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

Every agent DID is bound to an Ed25519 keypair. The DID says who the agent is and which domain and account stand behind it.

## `did:web`

HelixID identifies agents, services and accounts with `did:web`. Every DID has this shape:

```
did:web:<domain>[:<kind>]:<random hex>
```

| Identity | DID | Document |
| --- | --- | --- |
| Account | `did:web:<domain>:accounts:<hex>` | `https://<domain>/accounts/<hex>/did.json` |
| Agent | `did:web:<domain>:agents:<hex>` | `https://<domain>/agents/<hex>/did.json` |
| Service | `did:web:<domain>:services:<hex>` | `https://<domain>/services/<hex>/did.json` |

On the hosted service the domain is `api.helixid.dev`. A self-hosted server uses its own domain, set with `DID_DOMAIN`:

```bash
DID_METHOD=web
DID_DOMAIN=id.example.com
```

A verifier that meets one of these agents for the first time learns from the DID alone which domain to ask for the public key. No account, shared secret or prior exchange with that domain is needed. The document is the same on every fetch until the key changes, so this is a static-document read rather than a question about any particular request.

### The controller

An agent's DID document names its account's DID as its `controller`. The agent's identity credential is issued by that account DID, not by HelixID, and its revocation entry sits on the account's status list. See [Agent Credentials](./verifiable-credentials.md#who-issues-the-identity-credential).

On the open-source server the controller is the issuer DID from the environment: `HELIX_ISSUER_DID`, with its key in `HELIX_SIGNING_KEY`.

### The Entity Card

Next to the DID document sits the agent's **Entity Card**, `card.json`. The DID document links to it. The card publishes the agent's credentials: one `AgentIdentityCredential` and one `CapabilityAttestationCredential` per scope. A service reads the card when it verifies a call.

## Who holds the key

There are two choices, and both are supported.

| | Helix-held key (default) | Own key |
| --- | --- | --- |
| Private key | Kept by HelixID | Kept by the agent |
| Signing | The agent asks HelixID: `POST /v1/agents/{did}/sign`, through `HelixCustodialSigner` | Local, through `EnvSigner` |
| DID document and card | Served by HelixID | Served by HelixID, or by you on your own domain (`helix init`, then `helix activate`) |

A new account uses the Helix-held key with Helix hosting by default. A verifier treats both the same way: it checks a signature against the key in the DID document. See [Choosing key custody](../get-started/installation-and-modes.md#choosing-key-custody) and the [Security Model](../security/security-model.md#key-custody) for the trade-off.

## Other DID methods

The server's `DID_METHOD` setting also accepts `key` and `hedera`.

- **`did:key`** encodes the public key in the identifier itself, so there is nothing to fetch. It cannot express key rotation, service endpoints or deactivation.
- **`did:hedera`** reads the DID document from a public Hedera mirror node. It needs the optional [`@helixid/did-hedera`](../sdk/did-hedera.md) package.

## DID lifecycle

Agent and service DIDs are created for you when the agent or service is created. The DID routes below manage DIDs directly:

| Step | API | SDK / CLI |
| --- | --- | --- |
| Create DID | `POST /v1/dids` | `HelixClient.createDID()`, `helix did create` |
| Resolve DID | `GET /v1/dids/:did` | `HelixClient.resolveDID()` |
| Add service endpoint | `POST /v1/dids/:did/services` | `HelixClient.addServiceEndpoint()` |
| Remove service endpoint | `DELETE /v1/dids/:did/services/:endpointId` | `HelixClient.removeServiceEndpoint()` |
| Deactivate DID | `POST /v1/dids/:did/deactivate` | `HelixClient.deactivateDID()` |

Every write must be authorized by the server, and a server that configures no authorization for these routes refuses all of them. Deactivation is permanent — a deactivated DID resolves with `410`. Service endpoints must use HTTPS. Full request shapes are in the [HTTP API reference](../sdk/http-api.md).

## Identity is not authority

A DID proves *who signed*. It says nothing about what that signer may do — that is the job of [agent credentials](./verifiable-credentials.md) and [grants](./delegation.md). Conflating the two is the mistake that makes raw Ed25519 signing look like a sufficient substitute for HelixID; see [Why not just use raw Ed25519?](../comparisons/why-not-just-use.md#ed25519-signing-is-simpler).
