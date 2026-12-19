---
id: configuration
title: Environment & Configuration
sidebar_label: Environment & Configuration
sidebar_position: 2
description: Every environment variable the self-hosted helixid server reads, with defaults, bounds and guidance.
---

# Environment & Configuration

The self-hosted server (`helixid`, often run as `helix-api`) is configured entirely through environment variables. The values are validated at startup by the config schema in [`@helixid/core`](../sdk/core.md); an invalid or missing value stops the process with a message naming the variable. `helixid` reads that schema and no variables of its own.

This page describes `@helixid/core` **6.0.1**.

## How the environment is loaded

At startup the server reads `.env` from the working directory, then `.env.<NODE_ENV>` if `NODE_ENV` is set. A variable that is already set is never overwritten, so real environment variables win over `.env`, and `.env` wins over `.env.<NODE_ENV>`.

The file format is plain `KEY=value` lines. Surrounding quotes are stripped. Lines starting with `#` are ignored. A trailing `# comment` on a value line is **not** stripped, so keep comments on their own lines.

```bash
cp .env.example .env
pnpm dev
```

## Minimum viable configuration

The smallest working setup uses SQLite and `did:web` on `localhost`, and needs no external infrastructure:

```bash
NODE_ENV=development
PORT=3000
API_BASE_URL=http://localhost:3000

HELIX_STORAGE_ADAPTER=sqlite
DID_METHOD=web
DID_DOMAIN=localhost:3000

HELIX_SIGNING_KEY=<32-byte-ed25519-private-key-hex>
HELIX_ADMIN_API_KEY=<at-least-16-characters>
```

Two variables have no default and are always required: `HELIX_SIGNING_KEY` and `HELIX_ADMIN_API_KEY`. Others are required depending on your choices:

| If you use | You must also set |
| --- | --- |
| `DID_METHOD=web` (the default method) | `DID_DOMAIN` |
| `POST /v1/agents`, or the Console's Enroll screen, with any `DID_METHOD` | `DID_DOMAIN`. Agents get a `did:web` under it; without it, creating one answers `503`. |
| `HELIX_STORAGE_ADAPTER=postgres` (the default adapter) | `DATABASE_URL` |
| `HELIX_CACHE_ADAPTER=redis` | `REDIS_URL` |
| `DID_METHOD=hedera` | `HEDERA_OPERATOR_ID`, `HEDERA_OPERATOR_KEY`, `HELIX_ISSUER_DID` |
| `NODE_ENV=production` | `HELIX_KEY_STORE_KEK` and `AUDIT_RECORDER_SIGNING_KEY`. The server refuses to start without them. |

Set `API_BASE_URL` explicitly. Its built-in default is a placeholder that does not resolve, and the value is written into every credential as the address of its status list, and into every service's DID document as the API its consent requests go to.

## API

| Variable | Default | Notes |
| --- | --- | --- |
| `NODE_ENV` | `development` | `development`, `test`, or `production`. Log level is `info` in production and `debug` otherwise. |
| `PORT` | `3000` | 1–65535. The server listens on `0.0.0.0`. |
| `API_BASE_URL` | Unusable placeholder | The public URL of this API. Used to build status-list URLs, the consent page URL, and the audience of every signed request, so callers must be able to reach it. When it starts with `https:`, the consent page's session cookie is marked `Secure`. |

## DID method

| Variable | Default | Notes |
| --- | --- | --- |
| `DID_METHOD` | `web` | `web`, `key`, or `hedera`. If unset, `HELIX_DID_METHOD` is used; if that is unset too, `web`. |
| `DID_DOMAIN` | None | Required for `web`. The raw host this API is served from, optionally with a port: `id.example.com` or `localhost:3000`. No scheme, no path. |
| `HELIX_ISSUER_DID` | Depends on method | See below. |

What `HELIX_ISSUER_DID` defaults to:

| `DID_METHOD` | When unset | Constraint |
| --- | --- | --- |
| `web` | `did:web:<DID_DOMAIN>` | Must start with `did:web:`. |
| `key` | Derived from `HELIX_SIGNING_KEY` | Leave it unset. If you set it, it must be the `did:key` of that exact key; a mismatch is not caught at startup and shows up later as `VC_SIGNATURE_INVALID` on verification. |
| `hedera` | No default; required | Must look like `did:hedera:<testnet\|previewnet\|mainnet>:…`. |

Agents, services and owners created through `POST /v1/agents`, `POST /v1/services` and `POST /v1/owners` with Helix hosting get a DID of the shape `did:web:<DID_DOMAIN>:<kind>:<random hex>`, where `<kind>` is `accounts`, `agents` or `services`, whatever `DID_METHOD` says. The API serves each DID document at `/<kind>/<hex>/did.json`, the Entity Card at `/<kind>/<hex>/card.json`, and the issuer's document at `/.well-known/did.json`. `DID_DOMAIN` therefore has to be the host verifiers will actually fetch from, over HTTPS in any real deployment. `DID_METHOD` decides which method the issuer and `POST /v1/dids` use.

The open-source server has no accounts, so `HELIX_ISSUER_DID` is the `controller` named in each agent's DID document. It signs the agent's base visas (capability attestations, `CapabilityAttestationCredential`), the status list they sit on, and the revocation signals, with `HELIX_SIGNING_KEY`.

### Hedera

Used only with `DID_METHOD=hedera`, which also needs the [`@helixid/did-hedera`](../sdk/did-hedera.md) package installed next to the server. It is not a dependency of `@helixid/core`.

| Variable | Default | Notes |
| --- | --- | --- |
| `HEDERA_NETWORK` | `testnet` | `testnet`, `previewnet`, or `mainnet`. `mainnet` is refused unless `NODE_ENV=production`. |
| `HEDERA_OPERATOR_ID` | None | The paying account, for example `0.0.12345`. Required for `hedera`. |
| `HEDERA_OPERATOR_KEY` | None | That account's private key. Required for `hedera`. Every DID creation is a paid transaction. |
| `HEDERA_TOPIC_ID` | Empty | Accepted by the schema. Not read by the server code. |

## Storage

| Variable | Default | Notes |
| --- | --- | --- |
| `HELIX_STORAGE_ADAPTER` | `postgres` | `sqlite` or `postgres`. |
| `DATABASE_URL` | None | Postgres connection string. Required for `postgres`. |
| `HELIX_SQLITE_PATH` | `./data/helixid.sqlite` | SQLite file. A relative path is resolved against the server package directory, not the working directory. |

The default is `postgres`. If you want the single-file setup, set `HELIX_STORAGE_ADAPTER=sqlite` explicitly; otherwise startup fails asking for `DATABASE_URL`.

SQLite creates its own schema on first run; there is no migration step. To reset, delete the SQLite file and restart. Postgres needs the Prisma migrations applied (`prisma migrate deploy`) before the first start.

As a safety check, a server whose `NODE_ENV` is not `test` refuses to start against a Postgres database whose name contains `test`.

## Signing and admin access

| Variable | Notes |
| --- | --- |
| `HELIX_SIGNING_KEY` | Hex-encoded Ed25519 private key (raw 32 bytes, or PKCS8 DER seed hex). The issuer's key: it signs the base visas of every agent this server onboards, the issuer's status list, and the revocation signals. **This is the trust anchor for your entire domain.** If an issuer DID record already exists and its public key does not match this key, the server refuses to start. |
| `HELIX_ADMIN_API_KEY` | Required, at least 16 characters. Sent as `x-admin-api-key`. Protects creating agents, services and owners, their custody and keys, revoking agents, base visas and service visas, credential list, issue, register, revoke and renew, `POST /v1/status-list`, the revocation webhooks, and the audit log and recorder. See [HTTP API](../sdk/http-api.md#authentication). |

```bash
openssl rand -hex 32
```

:::danger[Never commit these]
`HELIX_SIGNING_KEY` signs every base visa this server issues. `HELIX_ADMIN_API_KEY` can create agents, give them scopes, and revoke anything. Keep both out of source control, out of committed env files, and out of logs. The schema enforces 16 characters for the admin key; use at least 32 random characters in any real environment. See the [Security Model](../security/security-model.md).
:::

## Key custody

The open-source server holds no agent keys. An agent created with `POST /v1/agents` generates its own key with `helix init`, and the server stores only the public key. A request for a Helix-held key (`keyCustody: "helix"`) is refused. A service created with `keyCustody: "self"` holds its own key the same way.

The server does hold two kinds of private keys, each encrypted with AES-256-GCM:

- **The users' consent keys.** When a user approves a consent request, the service visa (a grant, `DelegationCredential`) is signed with a `did:key` the server keeps for that user (one per service and service user). These keys live in the key store, encrypted under `HELIX_KEY_STORE_KEK`. They are shredded once every service visa they signed has expired.
- **Keys from the older onboarding paths.** Redeeming an enrollment token (`POST /v1/onboard`, or `POST /v1/agents` with `enrollmentToken`) and enrolling a service without a custody choice make the server generate the key itself. These keys are encrypted under `HOSTED_KEY_ENCRYPTION_KEY`.

| Variable | Default | Notes |
| --- | --- | --- |
| `HELIX_KEY_STORE_KEK` | `HOSTED_KEY_ENCRYPTION_KEY`; else random per process, outside production | The key-encryption key of the key store: exactly 64 hex characters (32 bytes). In production the server refuses to start without one (or `HOSTED_KEY_ENCRYPTION_KEY`). |
| `HELIX_KEY_STORE_KEK_ID` | `kek-1` | A label stored with each wrapped key. |
| `HOSTED_KEY_ENCRYPTION_KEY` | Random per process | 64 hex characters. Encrypts the keys of the older onboarding paths, and stands in for `HELIX_KEY_STORE_KEK` when that is unset. Unset, a random key is used even in production. |
| `KEY_ROTATION_OVERLAP_SECONDS` | `86400` | 0 to 30 days. How long a replaced key stays listed beside the new one after a rotation. A request may set its own. |

:::danger[Set the key-encryption keys before creating anything you want to keep]
If `HELIX_KEY_STORE_KEK` is unset outside production, the server generates a random key each time it starts. The users' consent keys encrypted under the previous process's key can no longer be decrypted after a restart, so the server can no longer sign with them: withdrawing a service visa they signed, or re-signing their status lists, fails. The rows are still in the database; they are just unreadable. The same goes for `HOSTED_KEY_ENCRYPTION_KEY` and the keys of the older onboarding paths. That is acceptable for a throwaway local run and nothing else.

Treat these keys like the signing key: generate them once (`openssl rand -hex 32`), store them in a secret manager, back them up, and never change them without a plan. Losing one has the same effect as leaving it unset.
:::

Agents that hold their own key are not affected: the server has no private key of theirs to lose.

### Own-hosted DIDs

An agent or service with `didHosting: "own"` publishes its `did.json` and `card.json` on its own domain. Until they resolve, the server re-checks them in the background.

| Variable | Default | Bounds | Notes |
| --- | --- | --- | --- |
| `CUSTODY_RECHECK_ENABLED` | `true` | `true`, `false` | Runs the background re-check. |
| `CUSTODY_RECHECK_TICK_SECONDS` | `60` | 5–3600 | How often each instance looks for subjects that are due. |
| `CUSTODY_RECHECK_INITIAL_INTERVAL_SECONDS` | `120` | 10–86400 | The first check, after the subject starts waiting. It then doubles after each check. |
| `CUSTODY_RECHECK_MAX_INTERVAL_SECONDS` | `3600` | 10–86400 | The longest gap between checks. |
| `CUSTODY_RECHECK_GIVE_UP_AFTER_SECONDS` | `259200` (3 days) | 60 to 30 days | When the server stops checking. |
| `CUSTODY_RECHECK_BATCH_SIZE` | `20` | 1–500 | Subjects checked per run, at most one per owner host. |

## Consent

| Variable | Default | Bounds | Notes |
| --- | --- | --- | --- |
| `CONSENT_REQUEST_TTL_SECONDS` | `600` | 30–86400 | How long a consent request waits for the user. |
| `CONSENT_MAX_WINDOW_SECONDS` | `31536000` (365 days) | 60 s to 5 years | The longest service visa a consent request may ask for. |
| `USER_KEY_SHRED_INTERVAL_SECONDS` | `3600` | 0–86400 | How often the server shreds user consent keys whose service visas have all expired. `0` turns the job off; run it with `POST /v1/consent/keys/shred` instead. |

## OAuth authorization server

For the authorization server MCP clients sign in through ([HTTP API](../sdk/http-api.md#oauth-authorization-server-for-mcp-clients),
[MCP Access](../concepts/mcp-access.md)), when the server mounts `oauthAuthorizationServerRoutes`: core's reference server
and the hosted API do; the open-source `helixid` server does not yet.

| Variable | Default | Bounds | Notes |
| --- | --- | --- | --- |
| `HELIX_OAUTH_SIGNING_KEY` | per-process key | Ed25519, hex | Signs access tokens. **Required with `NODE_ENV=production`**, and must differ from `HELIX_SIGNING_KEY` and `AUDIT_RECORDER_SIGNING_KEY`. Unset elsewhere, a random key is made at each start, so tokens do not survive a restart. Leave it out rather than empty: an empty value fails validation. |
| `HELIX_OAUTH_SIGNER_DID`, `HELIX_OAUTH_SIGNING_KID` | the key's `did:key`, `oauth-1` | — | Tokens carry `kid` `<did>#<fragment>`. |
| `HELIX_OAUTH_PREVIOUS_PUBLIC_KEYS` | none | JSON array | After a key rotation: the retired public JWKs (each with its `kid`), still published at `/oauth/jwks.json` until their tokens expire. |
| `HELIX_OAUTH_ACCESS_TOKEN_TTL_SECONDS` | `600` | 60–3600 | Access-token lifetime. |
| `HELIX_OAUTH_REFRESH_TOKEN_TTL_DAYS` | `30` | 1–365 | Refresh-token lifetime. Refresh tokens rotate on every use. |
| `HELIX_OAUTH_AUTHORIZATION_TTL_SECONDS` | `600` | 60–3600 | How long a sign-in (login and consent) may take. |
| `HELIX_OAUTH_CODE_TTL_SECONDS` | `60` | 10–600 | Authorization-code lifetime. |
| `HELIX_OAUTH_CLIENT_IDLE_DAYS` | `90` | 0–3650 | Registered clients unused this long are disabled. `0`: never. |
| `HELIX_OAUTH_SWEEP_INTERVAL_SECONDS` | `300` | 0–86400 | How often unanswered authorizations expire and idle clients are disabled. `0` turns the sweep off. |
| `HELIX_OAUTH_DCR_ENABLED` | `true` | `true`, `false` | Open dynamic client registration at `/oauth/register`. |

## Tokens and TTLs

The schema still accepts these four variables, but the server reads none of them:

| Variable | Default | Bounds | What actually applies |
| --- | --- | --- | --- |
| `ENROLLMENT_TOKEN_TTL_SECONDS` | `900` | 60–3600 | An enrollment token from `POST /v1/agents` lasts 24 hours, or the `expiry` given in whole days. One from `POST /v1/enrollment-tokens` lasts its `expiry` in days, or has no expiry. |
| `CHALLENGE_TTL_SECONDS` | `300` | 30–600 | A user challenge is valid for 300 seconds. |
| `VP_TTL_SECONDS` | `300` | 60–3600 | Nothing. Verifiable Presentations no longer exist. |
| `JWT_SESSION_TTL_SECONDS` | `600` | 60–3600 | Nothing. No route issues session tokens. |

A request proof's lifetime is not configured here. It is 60 seconds at most, and the agent that signs it sets it.

## Cache

| Variable | Default | Bounds | Notes |
| --- | --- | --- | --- |
| `HELIX_CACHE_ADAPTER` | `memory` | | `memory` (L1 only) or `redis` (L1 plus a shared L2). |
| `CACHE_ENABLED` | `true` | | `false` turns the API-side DID and status-list caches off entirely. |
| `REDIS_URL` | None | | Required for `redis`. |
| `CACHE_L2_ENABLED` | `true` | | With `redis`, set `false` to keep the configuration but run L1 only. |
| `DID_CACHE_L1_TTL_SECONDS` | `300` | 1–3600 | In-process DID document cache. |
| `DID_CACHE_L2_TTL_SECONDS` | `900` | 1–86400 | Redis DID document cache. |
| `STATUS_LIST_CACHE_L1_TTL_SECONDS` | `60` | 1–3600 | In-process cache of the signed status lists this API serves. |
| `STATUS_LIST_CACHE_L2_TTL_SECONDS` | `300` | 1–86400 | Redis cache of the same. |

The Redis layer is used only when all three hold: `HELIX_CACHE_ADAPTER=redis`, `CACHE_L2_ENABLED=true`, and `REDIS_URL` is set. Then Redis also carries the revocation signals between API instances. Revoking a credential or changing a DID evicts the affected entry from both layers on the instance that handled the request. See [Performance & Caching](../architecture/performance-and-caching.md) for what each layer does and what the TTLs trade off.

## Status lists and revocation signals

| Variable | Default | Bounds | Notes |
| --- | --- | --- | --- |
| `STATUS_LIST_TTL_SECONDS` | `3600` | 60–86400 | How long each signed status list is valid (`validUntil` minus `validFrom`). |
| `STATUS_LIST_REFRESH_BEFORE_SECONDS` | `300` | 0–3600 | The server re-signs a list this long before it expires. |
| `REVOCATION_WEBHOOK_URLS` | None | | Comma-separated URLs. Every revocation signal is pushed to each of them. `GET /v1/events/revocations` needs no configuration. |

## Session tokens

The server generates an Ed25519 key pair when it starts and serves the public key at `GET /v1/sessions/public-key`. No route issues session tokens any more, so nothing is signed with it. The API does not read `JWT_SECRET`.

## Audit log

Every audit event enters through the server's audit recorder, which keeps a signed, chained ledger in the database. These variables control the recorder and the additional structured-JSON output.

| Variable | Default | Notes |
| --- | --- | --- |
| `AUDIT_LOG_DESTINATION` | `stdout` | `stdout`, `file`, `both`, or `none`: where each event is also written as one JSON line. |
| `AUDIT_LOG_PATH` | `./data/audit.log` | Used when the destination is `file` or `both`. The directory is created if missing. |
| `AUDIT_SOURCE_ID` | `helix-api` | Names this API as the producer of its own events. 1–256 characters. |
| `AUDIT_INCLUDE_TOOL_NAMES` | `false` | Record tool names in tool events. |
| `AUDIT_EVIDENCE_KEY` | None | 64 hex characters. The AES-256-GCM key of the evidence vault. Unset, exact payloads are never kept and events carry no evidence. |
| `AUDIT_EVIDENCE_KEY_ID` | `evidence-key-v1` | A label for that key. |
| `AUDIT_RECORDER_SIGNING_KEY` | Random per process, outside production | Ed25519 private key, hex. The recorder signs every receipt with it. It must differ from `HELIX_SIGNING_KEY`. Required in production. Unset, each restart opens a new epoch in the ledger. |
| `AUDIT_RECORDER_DID`, `AUDIT_RECORDER_KID` | The `did:key` of the recorder key | The recorder's DID and key id in its receipts. |
| `AUDIT_RECORDER_MODE` | `managed` | `managed`: a ledger for every tenant that submits. `self-hosted`: only the tenants in `AUDIT_RECORDER_TENANTS`, by default this API's own. |
| `AUDIT_RECORDER_TENANTS` | None | A JSON array of party references, for `self-hosted`. |
| `AUDIT_RECORDER_WITNESS_PATH` | `data/audit-recorder-witness.json` in the server directory | The restore witness: what the recorder last committed. Keep it off the database's volume. |
| `AUDIT_RETENTION_MIN_DAYS` | `0` | 0–36500. A floor below which nothing is disposed, on top of the longest delegation lifetime. |

## Local development and testing only

| Variable | Notes |
| --- | --- |
| `DID_WEB_LOOPBACK_RESOLVE_HOST` | When the API resolves a `did:web` whose host is `localhost`, `127.0.0.1`, or `::1`, fetch from this host instead (for example `host.docker.internal`). For Docker demos where "localhost" inside the API container is not the machine the DID lives on. Never set it in production. |
| `HELIX_OUTBOUND_DEVELOPMENT` | `1` lets the server's outbound fetches use `http:` and non-public addresses; `0` forbids it. Unset, it follows `NODE_ENV`: allowed in `development` and `test`. |
| `HELIX_TEST_ONLY_REGISTRY_ORIGIN` | Stands a local server in for the Helix agent registry at `https://api.helixid.dev`. Tests only. |
| `HEDERA_MOCK` | `true` swaps in an in-memory Hedera client. Tests only. |
| `HEDERA_E2E_TESTNET` | Default `false`. Allows the end-to-end tests to write to Hedera testnet. **Never `true` in standard CI pipelines.** |

The config schema also defines variables for the hosted service (`HOSTED_*` other than `HOSTED_KEY_ENCRYPTION_KEY`, `GOOGLE_*`, `TURNSTILE_SECRET_KEY`). The self-hosted server does not read them. The settings of the hosted service's server, such as the console link and the connection expiry sweep, are in [Enterprise server settings](./enterprise-server-settings.md).

## Demo environments

The Docker demos in the `helixid` repo have their own `.env.example` files. The LLM settings differ per demo:

| Demo | `LLM_PROVIDER` | `LLM_API_KEY` |
| --- | --- | --- |
| Travel concierge (TypeScript and Python) | `anthropic` (default), `openai`, `azure`, or `gemini` | Required. `azure` also needs `AZURE_OPENAI_ENDPOINT` and `AZURE_OPENAI_DEPLOYMENT`; `AZURE_OPENAI_API_VERSION` is optional. |
| Consent demo (TypeScript and Python) | `gemini`, `openai`, or `anthropic` | Optional. With no key the demo runs a scripted planner. |

`LLM_MODEL` is an optional model override, in the TypeScript travel concierge read by the Gemini provider only. See [Examples](../examples/overview.md).
