---
id: configuration
title: Environment & Configuration
sidebar_label: Environment & Configuration
sidebar_position: 2
description: Every environment variable helix-api reads, with defaults and guidance.
---

# Environment & Configuration

`helix-api` is configured entirely through environment variables. The values are validated at startup by the config schema in [`@helixid/core`](../sdk/core.md); an invalid or missing value stops the process with a message naming the variable.

This page describes `@helixid/core` **4.1.0**.

## How the environment is loaded

At startup the server reads `.env` from the working directory, then `.env.<NODE_ENV>` if `NODE_ENV` is set. A variable that is already set is never overwritten, so real environment variables win over `.env`, and `.env` wins over `.env.<NODE_ENV>`.

The file format is plain `KEY=value` lines. Surrounding quotes are stripped. Lines starting with `#` are ignored. A trailing `# comment` on a value line is **not** stripped, so keep comments on their own lines.

```bash
cp .env.example .env
pnpm dev
```

## Minimum viable configuration

The smallest working setup uses SQLite and `did:key`, and needs no external infrastructure:

```bash
NODE_ENV=development
PORT=3000
API_BASE_URL=http://localhost:3000

HELIX_STORAGE_ADAPTER=sqlite
DID_METHOD=key

HELIX_SIGNING_KEY=<32-byte-ed25519-private-key-hex>
HELIX_ADMIN_API_KEY=<at-least-16-characters>
HELIX_KEY_STORE_KEK=<64-hex-characters>
```

Two variables have no default and are always required: `HELIX_SIGNING_KEY` and `HELIX_ADMIN_API_KEY`. Three more are required depending on your choices:

| If you use | You must also set |
| --- | --- |
| `DID_METHOD=web` (the default method) | `DID_DOMAIN` |
| `HELIX_STORAGE_ADAPTER=postgres` (the default adapter) | `DATABASE_URL` |
| `HELIX_CACHE_ADAPTER=redis` | `REDIS_URL` |
| `DID_METHOD=hedera` | `HEDERA_OPERATOR_ID`, `HEDERA_OPERATOR_KEY`, `HELIX_ISSUER_DID` |

Set `API_BASE_URL` explicitly. Its built-in default is a placeholder that does not resolve, and the value is written into every credential as the address of its status list.

## API

| Variable | Default | Notes |
| --- | --- | --- |
| `NODE_ENV` | `development` | `development`, `test`, or `production`. Log level is `info` in production and `debug` otherwise. |
| `PORT` | `3000` | 1–65535. The server listens on `0.0.0.0`. |
| `API_BASE_URL` | Unusable placeholder | The public URL of this API. Used to build status-list URLs inside credentials, so verifiers must be able to reach it. |

## DID method

| Variable | Default | Notes |
| --- | --- | --- |
| `DID_METHOD` | `web` | `web`, `key`, or `hedera`. If unset, `HELIX_DID_METHOD` is used; if that is unset too, `web`. |
| `DID_DOMAIN` | None | Required for `web`. The host this API is served from, for example `id.example.com` or `localhost:3000`. |
| `HELIX_ISSUER_DID` | Depends on method | See below. |

What `HELIX_ISSUER_DID` defaults to:

| `DID_METHOD` | When unset | Constraint |
| --- | --- | --- |
| `web` | `did:web:<DID_DOMAIN>` | Must start with `did:web:`. |
| `key` | Derived from `HELIX_SIGNING_KEY` | Leave it unset. If you set it, it must be the `did:key` of that exact key; a mismatch is not caught at startup and shows up later as `VC_SIGNATURE_INVALID` on verification. |
| `hedera` | No default; required | Must look like `did:hedera:<testnet\|previewnet\|mainnet>:…`. |

With `DID_METHOD=web`, every DID has the shape `did:web:<DID_DOMAIN>:<kind>:<random hex>`, where `<kind>` is `accounts`, `agents` or `services`. The API serves each DID document at `/<kind>/<hex>/did.json`, an agent's Entity Card at `/agents/<hex>/card.json`, and the issuer's document at `/.well-known/did.json`. `DID_DOMAIN` therefore has to be the host verifiers will actually fetch from, over HTTPS in any real deployment.

On the open-source server, `HELIX_ISSUER_DID` is the `controller` named in each agent's DID document. It issues the agent's identity credential, and it signs the status list that credential's revocation entry sits on, with `HELIX_SIGNING_KEY`.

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
| `HELIX_SIGNING_KEY` | Hex-encoded Ed25519 private key (raw 32 bytes, or PKCS8 DER seed hex) used to sign the credentials this server issues and its status lists. **This is the trust anchor for your entire domain.** If an issuer DID record already exists and its public key does not match this key, the server refuses to start. |
| `HELIX_ADMIN_API_KEY` | Required, at least 16 characters. Sent as `x-admin-api-key`. Protects creating agents and services, signing for an agent whose key the server holds, grants, credential list/register/revoke/renew, `POST /v1/status-list`, and the audit log. See [HTTP API](../sdk/http-api.md#authentication). |

```bash
openssl rand -hex 32
```

:::danger[Never commit these]
`HELIX_SIGNING_KEY` signs every credential this server issues. `HELIX_ADMIN_API_KEY` can create agents, issue grants and revoke credentials, **and ask the server to sign for any agent whose key it holds**. Keep both out of source control, out of committed env files, and out of logs. The schema enforces 16 characters for the admin key; use at least 32 random characters in any real environment. See the [Security Model](../security/security-model.md).
:::

## Key custody

An agent's or a service's key is held in one of two ways. With a **Helix-held key**, the server generates the Ed25519 key pair and stores the private key encrypted with AES-256-GCM under one key-encryption key. With its **own key**, the agent or service holds the private key and the server stores only the public key.

| Variable | Default | Notes |
| --- | --- | --- |
| `HELIX_KEY_STORE_KEK` | Random per process, outside production | The key-encryption key for Helix-held keys: exactly 64 hex characters (32 bytes). In production the server refuses to start without one. |

:::danger[Set this before creating anything you want to keep]
If `HELIX_KEY_STORE_KEK` is unset outside production, the server generates a random key each time it starts. Keys encrypted under the previous process's key can no longer be decrypted after a restart, so every agent with a Helix-held key can no longer sign. The rows are still in the database; they are just unreadable. That is acceptable for a throwaway local run and nothing else.

Treat this key like the signing key: generate it once (`openssl rand -hex 32`), store it in a secret manager, back it up, and never change it without a plan. Losing it has the same effect as leaving it unset.
:::

Agents that hold their own key are not affected: the server has no private key of theirs to lose.

## Tokens and TTLs

| Variable | Default | Bounds | Notes |
| --- | --- | --- | --- |
| `JWT_SESSION_TTL_SECONDS` | `600` (10 min) | 60–3600 | Accepted by the schema. |
| `CHALLENGE_TTL_SECONDS` | `300` | 30–600 | Accepted by the schema. |
| `ENROLLMENT_TOKEN_TTL_SECONDS` | `900` | 60–3600 | Accepted by the schema. |
| `VP_TTL_SECONDS` | `300` | 60–3600 | Accepted by the schema. Verifiable Presentations no longer exist, so it bounds nothing. |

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
| `STATUS_LIST_CACHE_L1_TTL_SECONDS` | `60` | 1–3600 | In-process cache of the status list this API serves. |
| `STATUS_LIST_CACHE_L2_TTL_SECONDS` | `300` | 1–86400 | Redis cache of the same. |

The Redis layer is used only when all three hold: `HELIX_CACHE_ADAPTER=redis`, `CACHE_L2_ENABLED=true`, and `REDIS_URL` is set. Revoking a credential or changing a DID evicts the affected entry from both layers on the instance that handled the request. See [Performance & Caching](../architecture/performance-and-caching.md) for what each layer does and what the TTLs trade off.

## Session tokens

Session JWTs are signed with an Ed25519 key pair generated when the API starts, and the public key is served at `GET /v1/sessions/public-key`. Restarting the API rotates it and invalidates outstanding session tokens. With more than one API instance, each has its own key.

The API does not read `JWT_SECRET`. That name belongs to applications using the SDK's HS256 `SessionManager`, which takes its own secret.

## Audit log

Audit events are always written to the database. These variables control the additional structured-JSON output.

| Variable | Default | Notes |
| --- | --- | --- |
| `AUDIT_LOG_DESTINATION` | `stdout` | `stdout`, `file`, or `both`. |
| `AUDIT_LOG_PATH` | `./data/audit.log` | Used when the destination is `file` or `both`. The directory is created if missing. |

## Local development and testing only

| Variable | Notes |
| --- | --- |
| `DID_WEB_LOOPBACK_RESOLVE_HOST` | When the API resolves a `did:web` whose host is `localhost`, `127.0.0.1`, or `::1`, fetch from this host instead (for example `host.docker.internal`). For Docker demos where "localhost" inside the API container is not the machine the DID lives on. Never set it in production. |
| `HEDERA_MOCK` | `true` swaps in an in-memory Hedera client. Tests only. |
| `HEDERA_E2E_TESTNET` | Default `false`. Allows the end-to-end tests to write to Hedera testnet. **Never `true` in standard CI pipelines.** |

The config schema also defines variables for deployment modes other than the self-hosted server. The self-hosted server does not read them, with one exception: `HOSTED_KEY_ENCRYPTION_KEY` is used as the key-encryption key when `HELIX_KEY_STORE_KEK` is unset.

## Demo environments

The Docker demos in the `helixid` repo have their own `.env.example` files. The LLM settings differ per demo:

| Demo | `LLM_PROVIDER` | `LLM_API_KEY` |
| --- | --- | --- |
| Travel concierge (TypeScript and Python) | `anthropic` (default), `openai`, `azure`, or `gemini` | Required. `azure` also needs `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_DEPLOYMENT`, and `AZURE_OPENAI_API_VERSION`. |
| Consent demo (TypeScript and Python) | `gemini`, `openai`, or `anthropic` | Optional. With no key the demo runs a scripted planner. |

`LLM_MODEL` is an optional model override. See [Examples](../examples/overview.md).
