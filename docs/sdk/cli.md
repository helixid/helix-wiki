---
id: cli
title: "@helixid/cli"
sidebar_label: "@helixid/cli"
sidebar_position: 5
description: The helix CLI — onboarding an agent that holds its own key, checking a GitHub connection, and operator workflows for DIDs, status lists and revocation.
---

# `@helixid/cli`

Command-line interface for HelixID. It onboards an agent that holds its own key (`helix init`), checks an agent's [connections](#connections) with no code (`helix connect`), and runs **operator** workflows: creating an issuer identity, publishing its status list, and issuing and revoking credentials from files.

```bash
npm install -g @helixid/cli
```

Binary: `helix`. This page describes `@helixid/cli` 0.7.0. (`helix --version` still prints `0.1.0`: the number is hard-coded.)

The Python SDK installs a `helix` command too, with `init`, `custody take`, `connect` and `connections` only: see [Python SDK](./sdk-py.md#the-helix-command).

## Commands

| Command | Purpose | Required options | Optional options |
| --- | --- | --- | --- |
| `helix init` | Onboard an agent that holds its own key. Generates the key on this host, registers only its public half, and writes `did.json`, `card.json`, `signing-key.env` and `helix-agent.json`. | `--token <token>`, `--out <dir>` | `--api-url <url>`, `--did <did>` (own hosting: the `did:web` you expect), `--kid <fragment>` (default `key-1`), `--no-activate` (own hosting: do not check or activate yet), `--env-var <name>` (default `HELIX_SIGNING_KEY`) |
| `helix custody take` | Move an agent, service or owner from a Helix-held key to its own key. This is a key rotation: the new key is generated on this host. | `--did <did>`, `--out <dir>` | `--api-url <url>`, `--api-key <key>` (default `$HELIX_API_KEY`), `--admin-key <key>` (default `$HELIX_ADMIN_API_KEY`), `--subject <agent\|service\|owner>` (default `agent`), `--overlap <seconds>` (how long both keys stay in the DID document) |
| `helix did create` | Create an issuer DID and its encrypted wallet file. For `--method web`, also creates the issuer's initial status list by default. | `--method <web\|hedera>`, `--wallet <path>` | `--domain <domain>` (required for `web`), `--network <testnet\|previewnet\|mainnet>` (default `testnet`), `--no-status-list`, `--status-list-length <bits>`, `--status-list-output <path>`, `--status-list-base-url <url>` |
| `helix issuer init` | Check that an issuer wallet loads, and print its DID, public key and verification method. | `--wallet <path>` | None |
| `helix status-list create` | Create a signed BitstringStatusList credential file. | `--length <bits>`, `--output <path>`, `--base-url <url>`, `--wallet <path>` | None |
| `helix vc issue` | Sign a `HelixAgentCredential` for an agent DID with the issuer wallet, and assign it an index in the status list file. | `--agent-did <did>`, `--scopes <csv>`, `--expires <duration>`, `--status-list <path>`, `--base-url <url>`, `--wallet <path>` | `--output <path>` (stdout if omitted), `--max-delegation-depth <depth>` (default `1`) |
| `helix revoke` | Revoke a credential by flipping its bit in the status list file. | `--vc-id <vcId>`, `--status-list <path>`, `--wallet <path>` | None |
| `helix agent onboard` | The legacy enrollment route (`POST /v1/onboard`): redeem an enrollment token minted with `POST /v1/enrollment-tokens` (self-hosted only; the hosted API does not serve this route). HelixID generates and keeps the agent's key; no file is written and no API key is needed. Prints the agent's DID and credential id. New agents are created in the console, or with `helix init`. | `--token <token>` | `--api-url <url>`, `--domains <csv>` (domains this agent will call) |
| `helix connect <connector>` | Check a connection end to end, as the agent: print the consent link (or "already connected"), wait for the user, then make one read-only GitHub call with a token. Never prints the token. `<connector>` is `github`. See [Connections](#connections). | `--repo <owner/repo>`, `--app-user-id <id>` | `--access <read\|write>` (default `read`), `--label <label>`, `--return-url <url>`, `--timeout <seconds>` (a whole number above 0, default `600`), `--api-url <url>` |
| `helix connections list` | The person's connections held by this agent (active, or still being linked). | `--app-user-id <id>` | `--connector <name>` (for example `github`), `--api-url <url>` |
| `helix connections disconnect` | Disconnect: Helix revokes the person's service visas and the upstream tokens. | `--app-user-id <id>` with `--connector <name>`, or `--connection <id>` | `--label <label>`, `--api-url <url>` |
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
| `HELIX_AGENT_DID` | `helix connect`, `helix connections` | The agent's DID. |
| `HELIX_API_KEY` | `helix connect`, `helix connections` | The agent's API key, when Helix holds its key. |
| `HELIX_SIGNING_KEY` | `helix connect`, `helix connections` | In place of `HELIX_API_KEY`: the agent's own private key, when it holds it. |
| `HELIX_API_URL` | `helix connect`, `helix connections` | Default for `--api-url`: `HELIX_API_URL`, else `https://api.helixid.dev`. |
| `HELIX_API_URL`, then `API_BASE_URL` | `helix init`, `helix custody take`, `helix agent onboard` | Default for `--api-url`: `HELIX_API_URL`, else `API_BASE_URL`, else `http://localhost:3000`. Not `https://api.helixid.dev`: against the hosted service, pass `--api-url https://api.helixid.dev` or set `HELIX_API_URL`. |
| `HELIX_API_KEY` | `helix custody take` | Default for `--api-key`: this agent's API key (hosted). Only an agent's own key may change its custody; a service or owner key is refused. |
| `HELIX_ADMIN_API_KEY` | `helix custody take` | Default for `--admin-key`: a self-hosted server's admin key. |
| `HELIX_OUTBOUND_DEVELOPMENT` | `helix init` (own hosting) | `1` lets the resolution check reach a loopback host, for a local test. Never in production. |

## Connections

`helix connect` checks an agent's connection to a person's GitHub end to end, with no code. It runs as the agent: it reads `HELIX_AGENT_DID` with `HELIX_API_KEY`, or with `HELIX_SIGNING_KEY` for an agent that holds its own key. See [Connections](../concepts/connections.md) for what a connection is.

```bash
export HELIX_AGENT_DID=did:web:...   # the agent, from the console
export HELIX_API_KEY=...             # the agent's API key, from the console
helix connect github --repo acme/api --access read --app-user-id u_42
helix connect github --repo acme/api --access write --with pulls,checks --app-user-id u_42
```

1. It asks Helix to connect the person's GitHub for that repository.
2. It prints the consent link, or "already connected" when an active connection already covers it. A second run asks the person for nothing.
3. It waits while the person approves on Helix and signs in at GitHub.
4. It gets a read-only token and makes one harmless GitHub call with it: it reads the repository's metadata. With `--access write` or `--with` the connection covers more, but the check still asks for a read-only token.
5. It prints success, or Helix's exact refusal with the console link that fixes it, as `Fix it here: <link>`. For example, an agent whose base visas lack `github:repo:write` gets a link to its Connectors section.

**The token is never printed.**

- `--app-user-id` is your app's own id for the person. Helix doesn't create an account for them, it only remembers which GitHub account they linked.
- `--access write` asks for read and write. Read and write also covers read.
- `--with <list>` asks for more than the code in the same repository, comma-separated. Names are case-insensitive and repeats are dropped. The agent's base visa must allow each one: the owner ticks the same options on the agent's GitHub connector in the console.

  | `--with` | Scope | What the agent can do |
  | --- | --- | --- |
  | `pulls` | `pulls:write` | Open and update pull requests (`gh pr create`; pushing the branch needs `--access write`) |
  | `issues` | `issues:write` | Open, edit and comment on issues |
  | `issues:read` | `issues:read` | Read issues |
  | `checks` | `checks:read` | See CI results (checks and commit statuses) |
  | `workflows` | `workflows:write` | Change GitHub Actions workflow files (needs `--access write`) |

  `workflows` without `--access write`, `issues` with `issues:read`, or anything not in the list is refused before anything is sent.
- When the person already has a connection that doesn't cover everything asked (say write, and now pull requests too), Helix makes a link for the old access plus the new, and the command prints "Your current connection does not cover: …; approve the new link (it replaces the old connection)". Approved, the new connection replaces the old one; declined, the old one stays.
- `--return-url` must be one of the agent's allowed return URLs.
- `--timeout` is how long to wait for the person: a whole number of seconds above 0, default 600. Anything else is refused.
- The person must open the link, approve and finish at GitHub in the same browser.
- A link nobody finishes expires after 10 minutes, and any GitHub token it picked up is revoked and deleted.

```bash
# The person's connections held by this agent (active, or still being linked)
helix connections list --app-user-id u_42 [--connector github]

# Disconnect: Helix revokes the person's service visas and the GitHub tokens
helix connections disconnect --app-user-id u_42 --connector github [--label work]
helix connections disconnect --connection conn_123
```

`helix connections list` prints one line per connection: its id, the connector's name, the label, the GitHub account, the status and the scopes.

The Python SDK's `helix` command has the same three commands, with the same options and output: see [Python SDK](./sdk-py.md#the-helix-command).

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
| `card.json` | The agent's Entity Card, with its base visas (capability attestations, `CapabilityAttestationCredential`) |
| `signing-key.env` | The private key, readable by its owner only (mode 0600). It sets `HELIX_AGENT_DID` and `HELIX_SIGNING_KEY` (or the name `--env-var` gives). |
| `helix-agent.json` | A summary of the enrolled agent |

With Helix hosting the agent is active at once. The command ends with what to do next. Load the file where the agent runs (`set -a; . ./agent/signing-key.env; set +a`), and the agent signs with [`EnvSigner`](./sdk-js.md#envsigner--own-key):

```typescript
const signer = await EnvSigner.fromEnv() // reads HELIX_AGENT_DID and HELIX_SIGNING_KEY
```

### Hosting the documents on your own domain

To host the DID document and card yourself, publish `did.json` and `card.json` where the output of `helix init` says. There is nothing more to run: HelixID activates the agent once both resolve from your domain. It checks that:

- `did.json` is the DID document of this DID and lists the key you registered;
- `card.json`, found from the DID document, is a valid Entity Card for the same DID and key.

The check runs:

- in `helix init`, right after enrolling, unless you pass `--no-activate`. If the documents are already live, the agent is active when the command ends;
- in the background: first after 2 minutes, then twice as long each time, at most an hour apart, stopping after 3 days;
- when you click **Check now** on the agent in the console. The console also checks when the agent's card comes into view or the tab regains focus. This still works after the background checks stop;
- when you call [`POST /v1/agents/:did/activate`](./http-api.md), or `activateAgent()` in [sdk-js](./sdk-js.md#own-key-onboarding) or `activate_agent()` in [sdk-py](./sdk-py.md#the-helix-command), which call that route.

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
`helix vc issue` and `helix revoke` work on local files with the issuer wallet's own key; they do not call a HelixID API. An agent created through the API or the console gets its base visas there, published on its Entity Card; it is revoked through the API (`POST /v1/agents/:did/revoke`) or the console, not with this command.
:::

:::caution[The issuer wallet is the trust anchor]
`--wallet issuer.enc` holds the key that every credential in your trust domain is signed with. Treat it accordingly — a KMS, an HSM, or at minimum encrypted-at-rest storage with IAM-scoped access. `helix wallet inspect` deliberately never prints the private key. See the [Security Model](../security/security-model.md).
:::

Set `--max-delegation-depth` explicitly on every credential you issue. See [Delegation](../concepts/delegation.md).
