---
id: cli
title: "@helixid/cli"
sidebar_label: "@helixid/cli"
sidebar_position: 5
description: The helix CLI — onboarding an agent that holds its own key, and operator workflows for DIDs, status lists and revocation.
---

# `@helixid/cli`

Command-line interface for HelixID. It onboards an agent that holds its own key (`helix init`, `helix activate`), and runs **operator** workflows: creating an issuer identity, publishing its status list, and issuing and revoking credentials from files.

```bash
npm install -g @helixid/cli
```

Binary: `helix`. This page describes `@helixid/cli` 0.4.1.

## Commands

| Command | Purpose | Required options | Optional options |
| --- | --- | --- | --- |
| `helix init` | Onboard an agent that holds its own key. Generates the key on this host, registers only its public half, and writes `did.json`, `card.json`, `signing-key.env` and `helix-agent.json`. | `--token <token>`, `--out <dir>` | `--api-url <url>`, `--did <did>`, `--kid <fragment>`, `--no-activate`, `--env-var <name>` (default `HELIX_SIGNING_KEY`) |
| `helix activate` | Own hosting: check that the published documents resolve from your domain, then activate the agent. | `--token <token>`, `--out <dir>` | `--api-url <url>` |
| `helix custody take` | Move an agent, service or owner from a Helix-held key to its own key. This is a key rotation: the new key is generated on this host. | `--did <did>`, `--out <dir>` | `--api-url <url>`, `--api-key <key>`, `--admin-key <key>`, `--subject <agent\|service\|owner>`, `--overlap <seconds>` |
| `helix did create` | Create an issuer DID and its encrypted wallet file. For `--method web`, also creates the issuer's initial status list by default. | `--method <web\|hedera>`, `--wallet <path>` | `--domain <domain>` (required for `web`), `--network <testnet\|previewnet\|mainnet>` (default `testnet`), `--no-status-list`, `--status-list-length <bits>`, `--status-list-output <path>`, `--status-list-base-url <url>` |
| `helix issuer init` | Check that an issuer wallet loads, and print its DID, public key and verification method. | `--wallet <path>` | None |
| `helix status-list create` | Create a signed BitstringStatusList credential file. | `--length <bits>`, `--output <path>`, `--base-url <url>`, `--wallet <path>` | None |
| `helix vc issue` | Sign a credential for an agent DID with the issuer wallet, and assign it an index in the status list file. | `--agent-did <did>`, `--scopes <csv>`, `--expires <duration>`, `--status-list <path>`, `--base-url <url>`, `--wallet <path>` | `--output <path>` (stdout if omitted), `--max-delegation-depth <depth>` (default `1`) |
| `helix revoke` | Revoke a credential by flipping its bit in the status list file. | `--vc-id <vcId>`, `--status-list <path>`, `--wallet <path>` | None |
| `helix agent onboard` | Redeem an enrollment token from `POST /v1/enrollment-tokens`. HelixID generates and keeps the agent's key; no file is written. | `--token <token>` | `--api-url <url>`, `--domains <csv>` |
| `helix wallet inspect` | Print a wallet's DID, public key and stored credentials. Never prints the private key. | `--wallet <path>` | None |

`--method` accepts `web` or `hedera`. `--expires` takes a number with an `s`, `m`, `h` or `d` suffix, for example `90d` or `24h`.

:::note[Removed commands and options]
`helix vc self-issue` and `--method key` are gone.
:::

## Environment variables

| Variable | Needed by | Purpose |
| --- | --- | --- |
| `HELIX_WALLET_PASSPHRASE` | Every command that reads or writes a wallet: `did create`, `issuer init`, `status-list create`, `vc issue`, `revoke`, `wallet inspect` | Wallet encryption passphrase. There is no command-line flag for it, so it never lands in shell history. |
| `HEDERA_OPERATOR_ID`, `HEDERA_OPERATOR_KEY` | `helix did create --method hedera` | The Hedera account that pays for anchoring the DID. This method also needs [`@helixid/did-hedera`](./did-hedera.md) installed. |
| `HELIX_API_URL` (or `API_BASE_URL`) | `helix init`, `helix activate`, `helix custody take`, `helix agent onboard` | Default for `--api-url`. If neither is set, the default is `http://localhost:3000`. |

## Onboarding an agent that holds its own key

An agent's key is held in one of two ways. With a **Helix-held key**, the default for a new account, there is nothing to run: create the agent, and it signs through `HelixCustodialSigner`. This section is for the other choice, an agent that holds its **own key**.

Create the agent with the own-key choice, in the console or through the API, and take the enrollment token you are given. Then, on the agent's host:

```bash
helix init --token <enrollment-token> --out ./agent --api-url https://api.helixid.dev
```

The key is generated on this host. Only its public half and a proof of possession are sent. `./agent` gets:

| File | What it is |
| --- | --- |
| `did.json` | The agent's DID document |
| `card.json` | The agent's Entity Card, with its credentials |
| `signing-key.env` | The private key, readable by its owner only. It sets `HELIX_SIGNING_KEY`. |
| `helix-agent.json` | A summary of the enrolled agent |

With Helix hosting the agent is active at once. The agent then signs with [`EnvSigner`](./sdk-js.md#envsigner--own-key).

### Hosting the documents on your own domain

To host the DID document and card yourself, publish `did.json` and `card.json` where the output of `helix init` says, then run:

```bash
helix activate --token <enrollment-token> --out ./agent
```

HelixID reads the two documents from your domain and activates the agent only if they list the key you registered.

## Typical issuer setup

Create the issuer identity and its status list in one step:

```bash
export HELIX_WALLET_PASSPHRASE='your-secret'

helix did create --method web --domain issuer.example.com --wallet ./issuer.enc
```

For `did:web`, this writes two things that you host on your domain:

1. the DID document, printed to the terminal, at `https://issuer.example.com/.well-known/did.json`;
2. the status list, written to `status-list.json` next to the wallet file, at `https://issuer.example.com/.well-known/helix-status-list.json`.

The status list defaults to 131,072 bits. Change the path, the public URL or the size with the `--status-list-*` options, or skip it with `--no-status-list`. The command refuses to overwrite an existing wallet file.

Confirm the issuer wallet is ready to sign:

```bash
helix issuer init --wallet ./issuer.enc
```

Issue a scoped credential to an agent DID:

```bash
helix vc issue \
  --agent-did <agent-did> \
  --scopes read:orders,write:orders \
  --expires 30d \
  --max-delegation-depth 1 \
  --status-list ./status-list.json \
  --base-url https://issuer.example.com/.well-known/helix-status-list.json \
  --wallet ./issuer.enc \
  --output ./vc-agent.json
```

The command updates the status list file in place, so publish the new file afterwards. Revoke the credential later the same way:

```bash
helix revoke --vc-id <vcId> --status-list ./status-list.json --wallet ./issuer.enc
```

Verifiers see the revocation the next time they fetch the status list from your server.

:::note[File-based issuance and a running HelixID API]
`helix vc issue` and `helix revoke` work on local files with the issuer wallet's own key; they do not call a HelixID API. An agent created through the API or the console gets its credentials there, published on its Entity Card, and they are revoked through the API (`POST /v1/vcs/:vcId/revoke`), not with this command.
:::

:::caution[The issuer wallet is the trust anchor]
`--wallet issuer.enc` holds the key that every credential in your trust domain is signed with. Treat it accordingly — a KMS, an HSM, or at minimum encrypted-at-rest storage with IAM-scoped access. `helix wallet inspect` deliberately never prints the private key. See the [Security Model](../security/security-model.md).
:::

Set `--max-delegation-depth` explicitly on every credential you issue. See [Delegation](../concepts/delegation.md).
