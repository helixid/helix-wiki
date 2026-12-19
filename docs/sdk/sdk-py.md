---
id: sdk-py
title: "helixid-sdk-py"
sidebar_label: Python SDK
sidebar_position: 2
description: The HelixID Python SDK — signers, the per-request proof, the MCP client transport, consent, hand-offs, connections, HelixClient, the helix CLI, and the LangChain, CrewAI and MCP middleware packages.
---

# `helixid-sdk-py`

The Python SDK. One distribution, four import packages. Install it in the agent, to sign each request, and in the service, to verify it. This page describes version 7.0.0.

```bash
pip install helixid-sdk-py
```

| Install | Adds | Python |
| --- | --- | --- |
| `pip install helixid-sdk-py` | `helix_sdk` (depends on `pynacl`, `cryptography`, `requests`) | 3.9+ |
| `pip install "helixid-sdk-py[langchain]"` | `langchain-core>=0.3` for `helix_langchain` | 3.10+ |
| `pip install "helixid-sdk-py[crewai]"` | `crewai>=1.0` for `helix_crewai` | 3.10+ |
| `pip install "helixid-sdk-py[mcp-middleware]"` | `mcp>=2.3,<3` (the MCP Python SDK 2.x) and `jsonschema>=4.18`, for `helix_mcp_middleware` and `helix_transport` | 3.10+ |
| `pip install "helixid-sdk-py[redis]"` | `redis>=5.0`, for `KYAOS_NONCE_STORE=redis` | 3.9+ |
| `pip install "helixid-sdk-py[dynamo]"` | `boto3>=1.28`, for `KYAOS_NONCE_STORE=dynamo` | 3.9+ |
| `pip install "helixid-sdk-py[all]"` | All of the above | 3.10+ |

:::note[The extras need Python 3.10]
The base package supports Python 3.9 (`requires-python = ">=3.9"`). The `mcp`, `langchain-core` and `crewai` dependencies carry a `python_version >= '3.10'` marker, so on 3.9 those extras install nothing: `helix_langchain`, `helix_crewai`, `helix_transport` and the MCP gate need 3.10. Importing `helix_langchain` or `helix_crewai` without its dependency raises `ImportError`.
:::

| Import package | Purpose |
| --- | --- |
| `helix_sdk` | The signers, the request proof (`kyaos`), the signing transport, consent, hand-offs, the registry client, the verifier, `HelixClient`, `SessionManager`, errors, and the `helix` command. |
| `helix_langchain` | LangChain tool wrapper and scope filter. |
| `helix_crewai` | CrewAI tool wrapper and scope filter. See [CrewAI](../integrations/crewai.md). |
| `helix_mcp_middleware` | The gate for MCP servers: HelixID agents or OAuth bearer tokens, per-tool scopes, audit. |

The SDK is synchronous (built on `requests`); the MCP transport and `HelixMcpGate` are async. It mirrors [`@helixid/sdk-js`](./sdk-js.md): same names in snake case, same wire format.

:::note[New in 6.1.0]
[Connections](#upstream-accounts-kyaosconnections) (`kyaos.connections`, with `git_env` and the chat tools), `app_user_id` in place of `for_user`, the [document size limit](#document-size-limit), and the `helix connect` and `helix connections` commands.
:::

## The model: the agent signs each request

An agent is its passport (its DID), its base visas (capability attestations, `CapabilityAttestationCredential`: one per scope, signed by the agent's account, the controller named in its DID document) and the service visas (grants, `DelegationCredential`) given to it. There is no identity credential. The base visas are published on the agent's Entity Card (`card.json`), which its DID document points to. The agent does not send them.

For each call, the agent signs a **request proof** with its key and puts it in the MCP request's `_meta["org.kya-os/request-proof"]`. When it acts for a user or another agent, the delegation chain rides in `_meta["org.kya-os/delegation-chain"]`. The service verifies both in its own process and reads the agent's card itself.

## Signers

A signer is whatever holds the agent's key, or reaches it. Application code is the same for both kinds. Only the line that builds the signer differs.

### `HelixCustodialSigner` — Helix-held key (default)

HelixID keeps the key. The signer holds no key: each signature calls `POST /v1/agents/{did}/sign` and checks that a 64-byte signature with the expected `kid` comes back.

```python
from helix_sdk import HelixCustodialSigner

# Reads HELIX_AGENT_DID and HELIX_API_KEY; signs at https://api.helixid.dev.
signer = HelixCustodialSigner()
```

The constructor is `HelixCustodialSigner(did=None, api_url=None, kid=None, subject="agent", admin_api_key=None, api_key=None, http=None, client=None, env=None)`.

| Argument | Default |
| --- | --- |
| `did` | `HELIX_AGENT_DID` from `env`. |
| `api_key` | `HELIX_API_KEY` from `env`. It raises when there is no key, admin key or client. A key is tied to one agent: it can only sign for that agent. |
| `admin_api_key` | None. Self-hosted server: the admin key, in place of `api_key`. |
| `api_url` | `HELIX_API_URL` from `env`, else `https://api.helixid.dev`. |
| `kid` | `key-1` (for a `did:key`, its multibase value). |
| `subject` | `agent`. Also `service` or `owner`. |
| `env` | `os.environ`. |

### `EnvSigner` — own key

The agent holds its key. The signer reads it from an environment variable at each signature and never keeps it.

```python
from helix_sdk import EnvSigner

# Reads HELIX_AGENT_DID and HELIX_SIGNING_KEY, and finds the key's id in the DID document.
signer = EnvSigner.from_env()
```

The constructor is `EnvSigner(did=None, kid=None, env_var="HELIX_SIGNING_KEY", env=None)`. `did` defaults to `HELIX_AGENT_DID`; `kid` to `key-1` (for a `did:key`, its multibase value). `EnvSigner.from_env(*, env_var, env, did, resolve_did)` works out the public key, reads the agent's published DID document once and takes the `kid` of the matching key; it raises `ValueError` when there is none. Unlike the JavaScript SDK, `helix_sdk.EnvSigner` and `helix_sdk.kyaos.EnvSigner` are the same class.

### Environment variables

| Variable | Read by | Meaning |
| --- | --- | --- |
| `HELIX_AGENT_DID` | both signers, `helix_transport` | The agent's DID, when `did` is not passed. |
| `HELIX_SIGNING_KEY` | `EnvSigner`, `helix_transport` | The agent's own Ed25519 private key (raw 32-byte hex or PKCS8 seed hex). |
| `HELIX_API_KEY` | `HelixCustodialSigner`, `helix_transport`, the gate's audit, `helix custody take` | The agent's (or service's) API key. |
| `HELIX_API_URL` | `HelixCustodialSigner`, the gate's audit, `helix` | Where the Helix-held key signs (default `https://api.helixid.dev`). `HelixClient` does not read it. |

## The `helix` command

An agent that holds its own key is enrolled with `helix init`. The package installs a `helix` console script (renamed from `helix-custody` in 4.0.0) with the same commands and options as the JavaScript [`helix`](./cli.md#onboarding-an-agent-that-holds-its-own-key) for custody and [connections](./cli.md#connections). It also runs as `python -m helix_sdk.custody`.

| Command | Flags |
| --- | --- |
| `helix init` | `--token` and `--out` (required), `--api-url`, `--did`, `--kid` (default `key-1`), `--no-activate`, `--env-var`, `--json` |
| `helix custody take` (alias `helix take`) | `--did`, `--out` (required), `--api-url`, `--api-key` (default `$HELIX_API_KEY`), `--admin-key` (default `$HELIX_ADMIN_API_KEY`), `--subject agent\|service\|owner` (default `agent`), `--overlap`, `--json` |
| `helix connect github` | `--repo` and `--app-user-id` (required), `--access read\|write` (default `read`), `--with` (`pulls`, `issues`, `issues:read`, `checks`, `workflows`), `--label`, `--return-url`, `--timeout` (a whole number of seconds above 0, default 600), `--api-url` |
| `helix connections list` | `--app-user-id` (required), `--connector`, `--api-url` |
| `helix connections disconnect` | `--app-user-id` with `--connector`, or `--connection`; `--label`, `--api-url` |

`--api-url` defaults to `$HELIX_API_URL`, else `$API_BASE_URL`, else `http://localhost:3000`. On the hosted API, `helix custody take` needs the agent's own API key: a service or owner key is refused. `helix init` writes `did.json`, `card.json`, `signing-key.env` (mode 0600, holding `HELIX_AGENT_DID` and `HELIX_SIGNING_KEY`) and `helix-agent.json`. The exit code is 0 when the command ran (also when the agent still waits for its documents), 1 with the error on stderr. The same steps are the functions `helix_init` and `change_to_self_custody`. HelixID activates an agent on your own domain by itself once its documents resolve (see [Hosting the documents on your own domain](./cli.md#hosting-the-documents-on-your-own-domain)). To check at a time you choose, call `activate_agent`, which calls `POST /v1/agents/:did/activate`, or click **Check now** in the console.

`helix connect` and `helix connections` run as the agent: `HELIX_AGENT_DID` with `HELIX_API_KEY`, or with `HELIX_SIGNING_KEY` for an agent that holds its own key. Their `--api-url` defaults to `$HELIX_API_URL`, else `https://api.helixid.dev`. `helix connect github --repo acme/api --access read --app-user-id u_42` prints the consent link (or "already connected"), waits for the user, gets a token and makes one harmless GitHub call, then prints success or Helix's refusal with its fix link. It never prints the token. See [Connections](./cli.md#connections) on the CLI page.

The DID, wallet, status-list and credential commands of the JavaScript CLI have no Python equivalent.

## The request proof

```python
import requests
from helix_sdk import kyaos

request = kyaos.with_request_proof(
    {"name": "lookup_order", "arguments": {"orderId": "ORD-1001"}},
    signer,
    audience="did:web:orders.example.com",
)

requests.post(
    "https://orders.example.com/mcp",
    headers={"accept": "application/json, text/event-stream"},
    json={"jsonrpc": "2.0", "id": 1, **request},
)
```

`with_request_proof(call, signer, *, audience, chain=None, cnf_jkt=None, now_ms=None, ttl_seconds=60, nonce=None)` takes a tool call (`{"name", "arguments"}`) or a JSON-RPC request (`{"method", "params"}`) and returns `{"method", "params"}` with the proof at `params["_meta"]["org.kya-os/request-proof"]` (and the chain at `params["_meta"]["org.kya-os/delegation-chain"]`). Other `_meta` members are kept. The call is a normal MCP JSON-RPC `tools/call`, POSTed to the service's `/mcp`.

| Argument | Purpose |
| --- | --- |
| `audience` | The service's DID. Required. The proof is valid at that service only. |
| `chain` | The service visas the agent acts under: the delegation chain, root to leaf, at most 10 service visas. Leave it out when the agent acts on its own base visas. |
| `cnf_jkt` | The RFC 7638 thumbprint of the key an access token is bound to. |
| `ttl_seconds` | 1 to 60. Default 60. |

A proof is bound to one request body and one service. It carries a nonce and lives 60 seconds at most. Sign a fresh one for every call; the verifier refuses a proof it has already seen.

`kyaos.mint_request_proof()` returns the proof alone and `kyaos.attach_chain(hops)` the `_meta` member that carries a chain.

## The signing transport for the MCP client

```python
from mcp import Client
from helix_sdk import helix_transport

async with Client(helix_transport("https://orders.example/mcp", app_user_id="ada")) as client:
    result = await client.call_tool("lookup_order", {"orderId": "o-1"})
```

`helix_transport(url, **options)` is an MCP client transport, so it also works with a `ClientSession`. It needs the `mcp-middleware` extra.

- **Signer.** Default from the environment: `HELIX_SIGNING_KEY` set → `EnvSigner.from_env()`; else `HELIX_API_KEY` set → `HelixCustodialSigner()`; else it raises.
- **Service DID.** Read from the service's `/.well-known/mcp`. Pass `service_did` to skip that.
- **Signed answers.** When the service says it signs its answers, an answer whose signature does not hold is a JSON-RPC error (code `-32603`). `require_signed_answers` overrides.
- **Consent.** The call returns a normal tool result asking the user to open the link and approve, then ask again. The next call carries the service visa. The option for the user is `app_user_id`, your app's own id for them (`user` is its earlier name); without one, a service that asks for consent makes the call fail with `for_user_required`.

Other options: `grants`, `on_authorization_required`, `resolve_did`, `env`, `headers`, `http`, `on_error`, `clock`, `timeout` (default 30 s).

## Acting for a user: `kyaos.consent`

A service that needs a user's consent answers with `needs_authorization`: a link to the service's own login and consent page and a single-use resume token. The user signs in there, is sent to Helix's consent page, picks a duration and which of the requested scopes to keep, and signs one service visa with their own key. A service visa is never renewed.

```python
result = kyaos.consent.call_with_consent(
    {"name": "place_order", "arguments": {"item": "tea"}},
    signer=signer,
    service_did="did:web:orders.example.com",
    send=send,                # sends one signed tools/call, returns the JSON-RPC result; raises with .status on a refusal
    resolve_did=resolve_did,  # resolves the service's DID document
    app_user_id="ada",        # your app's own id for the user
    on_authorization_required=lambda prompt: print(f"Open {prompt.authorization_url} to allow this"),
)
```

`call_with_consent(call, *, signer, service_did, send, resolve_did, grants=None, app_user_id=None, for_user=None, user=None, on_authorization_required=None, wait_for_user=True, timeout_seconds=300.0, interval_seconds=1.0, http=None, sleep=time.sleep, clock=None)` returns `CalledWithConsent(status="ok")` or, with `wait_for_user=False`, `AuthorizationRequired(status="authorization_required", authorization_url, scopes, expires_at, message, helix_consent)`.

- `app_user_id` is required once the service asks for consent; without it the call raises `ConsentFlowError` with reason `for_user_required`. `for_user` and `user` are its earlier names and still work; given with a different value, the call raises `ConsentFlowError` with reason `app_user_id_conflict`.
- A consent refusal carries `fix_url` when Helix sent a link to the console page that fixes it.
- It checks the service's signature on the challenge, and that the Helix the challenge names is one the service's DID document names (`helix_url_mismatch` otherwise).
- It reads back a service visa the user already gave, filed at Helix under `app_user_id`, so a restart needs no new prompt.
- A 401 or 403 with a held service visa drops the service visa and retries once without it.

`ConsentGrants` is the in-memory cache, per service and user; nothing is written to disk. Lower-level helpers mirror the JavaScript SDK: `find_consent_grants`, `find_filed_consent_grants`, `find_challenge_consent`, `await_challenge_consent`, `list_consent_grants`, `withdraw_consent`, and on the service side `create_consent_request`, `sign_consent_pass` (120 s at most) and `consent_page_url`.

For HelixID OAuth sign-in, the service's login page signs a login assertion with `kyaos.consent.sign_oauth_login_assertion(helix_url, signer, authorization_id, service_user_id)` (120 s at most) and sends the browser to `oauth_login_url(helix_url, assertion)`; `helix_mcp_middleware.create_helix_oauth_login()` wraps both (see [below](#helixid-oauth-your-own-keys-and-credentials-required)).

`kyaos.handle_needs_authorization()` checks a `needs_authorization` answer before the link is shown to anyone, and `kyaos.retry_with_resume()` sends a retry with the resume token (`_kyaos_resume`) and the service visa (`_kyaos_delegation`).

## Hand-offs and the registry

`kyaos.hand_off(helix_url, signer, invoker, scopes, *, chain=None, service_did=None, valid_until=None, caveats=None, sign_own_list=None, http=None, resolve_card=None, check_depth=True, now=None)` signs a service visa for another agent with the agent's own signer and has Helix keep a copy. It returns `{"link", "chain"}`. It checks the `maxDelegationDepth` limits first. `service_did` is required without `chain`; `valid_until` defaults to the parent service visa's end, or one hour for a hand-off of the agent's own. A refusal raises `HandOffError` with `step` (`depth`, `entry`, `list`, `copy`).

`kyaos.registry.create_registry_client()` returns a client with `find_agents(q)`, `lookup(did)` and `resolve(url, expected_did=None)` (checks a service's DID from its `/.well-known/mcp`). `kyaos.registry.publish(signer, helix_url=None)` registers a discoverable agent that holds its own key.

## Upstream accounts: `kyaos.connections`

On the hosted service, an agent can link its user's upstream account (GitHub first) through Helix, and ask Helix for a token each time it needs the upstream API. Only an agent is needed: no service, no service API key and no gate. How connections work, what the user sees, and the console side are in [Connections](../concepts/connections.md), with TypeScript and Python side by side.

```python
import os, subprocess
from helix_sdk import HelixCustodialSigner, kyaos

connections = kyaos.connections.create_connections_client("https://api.helixid.dev", HelixCustodialSigner())
scope = kyaos.connections.repo_scope("read", "acme/api")

started = connections.connect("github-app", [scope], app_user_id="u_42")
if started["outcome"] != "already_connected":
    print(f"Open {started['authorizationUrl']}")
connection = connections.wait_until_active(started)   # at once when already_connected

token = connections.get_token(connection=connection["id"], scope=[scope])   # an UpstreamToken
subprocess.run(["git", "clone", "https://github.com/acme/api.git"], env={**os.environ, **kyaos.connections.git_env(token)}, check=True)
```

`app_user_id` is your app's own id for the person. Helix doesn't create an account for them, it only remembers which GitHub account they linked. `user_ref` is its earlier name and still works; given with a different value, the call is refused before anything is sent (`ConnectionFlowError`, `helix_code` `invalid_request`). The SDK signs `userRef` with the same value next to `appUserId`, and reads an answer with no `outcome` as `link_created`, so it still works with a Helix server from before `appUserId`.

`create_connections_client(helix_url, signer, **options)` returns a `ConnectionsClient`. Its options are `http` (a `requests`-shaped client, default `requests`), `clock`, `sleep` and `timeout` (30 seconds per HTTP answer).

| Method | What it does |
| --- | --- |
| `connect(connector, scopes, app_user_id=None, *, label=None, return_url=None)` | `POST /v1/connections`. Returns a dict with `outcome`: `link_created`, `link_reused` (both with `authorizationUrl` and `expiresAt`) or `already_connected` (no link). When the link [replaces](../concepts/connections.md#asking-for-more-than-the-connection-covers) a connection that does not cover everything asked, it also has `missing_scopes` and `replaces` (Helix sends `missingScopes`, which stays too). `ConnectOutcomes` names the three. `return_url` must be one of the agent's allowed return URLs. |
| `status(connection_id)` | `GET /v1/connections/:id`. |
| `list(app_user_id, *, connector=None)` | `GET /v1/connections`. The person's live connections held by this agent, newest first. |
| `wait_until_active(connection, *, timeout_seconds=600.0, interval_seconds=2.0)` | Polls until active. Pass `connect`'s result to return at once for `already_connected`, or a connection id. Raises `connection_not_active` or `connection_timeout`. |
| `get_token(*, connection=None, connector=None, app_user_id=None, label=None, resource=None, scope=None, grant=None)` | `POST /v1/token`, by connection id or by connector and `app_user_id`. `scope` is required, for example `[repo_scope("read", "acme/api")]`: left out or empty, it raises `scope_required` ("Name the scope, e.g. repo:read:owner/repo") and sends nothing. A token answer with no token is refused. Returns an `UpstreamToken` (`access_token`, `token_type`, `expires_in`, `scopes`) whose `repr` leaves the token out. With `connection` and no `resource`, none is sent and Helix uses the connection's connector's own. |
| `revoke(connection_id)` | `DELETE /v1/connections/:id`. |
| `disconnect(*, connection=None, connector=None, app_user_id=None, label=None)` | One connection by id, or every active one at a connector for that person. |

`kyaos.connections.github_scope(kind, level, repository)` builds a GitHub scope, `<kind>:<level>:<owner>/<repo>`: `repo` (read or write), `pulls` (read or write), `issues` (read or write), `checks` (read) or `workflows` (write). Any other kind or level raises `ConnectionFlowError` with `helix_code` `invalid_scope` before anything is sent. The types are `GitHubScopeKind` and `GitHubScopeLevel`; `GITHUB_SCOPE_LEVELS` maps each kind to its levels. `repo_scope(access, repository)` still builds the code scope. What each lets the token do is in [Connections](../concepts/connections.md#what-an-agent-can-ask-for). `CONNECTOR_RESOURCES` has `github-app` only: GitHub means Helix's GitHub App.

```python
from helix_sdk.connections import github_scope, repo_scope

scopes = [repo_scope("write", "acme/api"), github_scope("pulls", "write", "acme/api")]   # push, then gh pr create
```

One token carries the same permissions in every repository it names: ask for different permissions in different repositories in separate token requests.

`kyaos.connections.git_env(token)` takes the `UpstreamToken` or its `access_token`, and returns the environment for one `git` or `gh` command: `GIT_CONFIG_COUNT` / `GIT_CONFIG_KEY_0` / `GIT_CONFIG_VALUE_0` for a per-command `http.https://github.com/.extraheader`, `GIT_TERMINAL_PROMPT=0`, and `GH_TOKEN`. The token never goes in a URL. Merged over an environment that already sets those `GIT_CONFIG_*` variables, it replaces them. Get one token per action. See [Use the token with `git` and `gh`](../concepts/connections.md#use-the-token-with-git-and-gh).

`kyaos.connections.tools(connections, app_user_id)` returns three chat tools, in this order: `list_connections`, `disconnect_connection` and `request_connection`, as `ConnectionTool` objects (`name`, `description`, `input_schema`, `execute(arguments)`, and `to_dict()`, an Anthropic tool definition). They behave as in [JavaScript](./sdk-js.md#chat-tools-list_connections-disconnect_connection-request_connection); a refusal comes back to the model as `{"ok": False, "error", "message", "fixUrl"?}`.

`request_connection` takes `{"repository": "owner/repo", "access": "read" | "write", "extras"?: [...]}` and calls `connect` for `github-app`. `extras` adds scopes in the same repository: `pulls` (`pulls:write`), `issues:read`, `issues:write`, `checks` (`checks:read`) and `workflows` (`workflows:write`, only with `access` `write`). An unknown extra, both issues levels, or `workflows` with `access` `read` is refused before anything is sent (`{"ok": False, "error": "invalid_request", ...}`). It answers with the link for the user, or "already connected", and never with a token:

```python
{"ok": True, "status": "link", "authorizationUrl": ..., "expiresAt": ..., "connectionId": ...}  # link_created or link_reused
{"ok": True, "status": "already_connected", "connectionId": ...}
```

When the link replaces a connection that does not cover everything asked, the answer also has `missingScopes` and a `message`, for example: "The current connection does not cover: open and update pull requests in acme/api. Show the user this link to approve; the old connection is replaced when they do."

Its description tells the model when to ask for each extra, to show the link to the user and wait for them, and that `already_connected` means carry on.

Refusals raise `ConnectionFlowError` (`helix_sdk.errors`, also `kyaos.ConnectionFlowError`) with `reason` (`ConnectionReasons`: `connection_refused`, `connection_not_active`, `connection_timeout`, `connection_unreachable`, `connection_resource_required`, `scope_required`), `helix_code`, and `fix_url` when Helix sent a link to the page that fixes it: the console, or for `upstream_permission_missing` (HTTP 403) the GitHub App's installation settings on GitHub, where the account owner accepts the new permission.

## Document size limit

Documents that come from outside are refused for their size alone, before they are validated: Entity Cards, credentials and hops, status lists, JWTs and JWS, and audit events. The limit is 1 MiB by default (`helix_sdk.document_limits.DEFAULT_MAX_DOCUMENT_BYTES`). `helix_sdk.document_limits.set_max_document_bytes(n)` changes it for the process (`None` restores the default), and `get_max_document_bytes()` reads it. The status list readers, `helix_sdk.verifier.create_status_list_fetcher` and `validate_json_schema` also take `max_document_bytes`. The refusal codes and messages are the same as in JavaScript (a JWS is `jws_malformed`).

When the SDK fetches a document itself (the status list fetcher, Entity Cards and DID documents, the did:web resolvers, the hand-off's card read), it measures the raw body before parsing it: a declared `content-length` over the limit is refused before the body is read, and a body is read only up to the limit. A fetch function you pass in that returns the raw body as `bytes` is measured the same way; one that returns parsed JSON is measured once parsed.

## `HelixClient`

`HelixClient` is a typed client for the HelixID API's management routes. API errors are raised as typed `HelixError` subclasses with `code`, `message` and `http_status`.

```python
import os
from helix_sdk import HelixClient

client = HelixClient(os.environ["HELIX_API_URL"], admin_api_key=os.environ["HELIX_ADMIN_API_KEY"])
```

The constructor is `HelixClient(base_url=None, admin_api_key=None, api_key=None)`.

| Call | Mode |
| --- | --- |
| `HelixClient()` | SDK-only. Every API method raises `SDKOnlyModeNoAPIError`. |
| `HelixClient(base_url)` | A self-hosted HelixID API, unauthenticated routes only. |
| `HelixClient(base_url, admin_api_key=...)` | Self-hosted, with the admin key sent as `x-admin-api-key`. |
| `HelixClient(api_key=...)` | An API key for the hosted HelixID API, sent as a bearer token. `base_url` defaults to `https://api.helixid.dev` when omitted; pass it to override. A hosted API key authorizes none of the management methods (`403 API_KEY_NOT_ALLOWED`); only the routes that need no key work. |

`HELIX_API_URL` is not read from the environment (since 1.0.0); pass the URL yourself.

| Method | Purpose |
| --- | --- |
| `create_did(subject_type, domains=None)` | Generate a keypair locally and call `POST /v1/dids`. Returns `did`, `didDocument`, `hederaTransactionId`, `keyPair`. Not used for agents. |
| `resolve_did(did, live=False)` | Resolve a DID through the API. |
| `add_service_endpoint(did, endpoint)` / `remove_service_endpoint(did, endpoint_id)` | Add or remove a DID service endpoint. |
| `deactivate_did(did, reason)` | Deactivate a DID. |
| `create_service(service_name, display_name, verified_domain, api_endpoint=None)` | Sends `POST /v1/services` with `serviceName`, `displayName` and `verifiedDomain`. **Does not work against core 6.x:** the route needs `name`, `domain` and `requiredScopes`, and answers `400 VALIDATION_ERROR`. Call the route directly with `{ name, domain, requiredScopes }` (see [HTTP API](./http-api.md)). |
| `issue_vc(**options)` | `POST /v1/vcs`. `expiresInSeconds` defaults to 90 days. |
| `get_vc(vc_id)` | Fetch VC details. |
| `list_vcs(subject_did=None, status=None, limit=None)` | List VC summaries. |
| `revoke_vc(vc_id)` | `POST /v1/vcs/:vcId/revoke`. |
| `renew_vc(vc_id, privilege_scopes=None, expires_in_seconds=None)` | Renew a VC. The server renews only user credentials; base visas and service visas are refused. |
| `register_vc(vc)` | `POST /v1/vcs/register`. Registers a credential signed outside the server. |
| `check_vc_status(vc)` | Returns the status string from `GET /v1/vcs/:vcId/status`. |
| `get_status_list(list_id)` | Fetch a status list credential. |
| `create_status_list(**options)` | `POST /v1/status-list`. |
| `get_audit_log(event_type=None, since=None, limit=None, family=None, cursor=None)` | Read the audit log, one page at a time: `{"items", "nextCursor"}`. |
| `onboard_agent(enrollment_token, domains=None)` | `POST /v1/onboard`, the legacy enrollment route: the server generates and holds the key. Returns `{agentDid, vcId}`. Create agents in the console or with `helix init` instead. |
| `request_user_challenge(user_did)` / `verify_user_challenge(challenge_id, signature)` | Request and answer a user-verification challenge. |
| `fetch_session_public_key()` / `verify_session_token(token, public_key_hex)` | Fetch the API's session public key, and verify a session token against it. |

Service visas have no `HelixClient` method. A chain starts at user consent (`kyaos.consent`) or with a hand-off the agent signs itself (`kyaos.hand_off`). See [Delegation & Service Visas](../concepts/delegation.md).

## `SessionManager`

```python
from helix_sdk import SessionManager

sessions = SessionManager(secret=os.environ["JWT_SECRET"], ttl=600)

token = sessions.issue(agent_did, scopes)
claims = sessions.verify(token)   # {"agentDid", "scopes", "delegationChain", "iat", "exp", "jti"}
```

A verifier-owned session token, signed with HMAC (HS256) using a symmetric secret. Nothing here talks to the API.

- `SessionManager(secret, ttl)` raises `ValueError` when the secret is shorter than 16 characters or `ttl` is not a positive integer (seconds).
- `issue(agent_did, scopes, delegation_chain=None)` returns the token.
- `verify(token)` returns the claims and raises `ValueError` on a bad signature, an unsupported header or an expired token.

Use this only when you control every verifier and can store and rotate the secret. A session outlives revocation checks for as long as its `ttl`, so keep it short.

## Local signing primitives

Agents do not use these. They remain for other actors that sign with their own keys.

| Export | Purpose |
| --- | --- |
| `generate_key_pair()`, `derive_public_key()`, `sign_data()`, `verify_signature()`, `public_key_to_multibase()`, `multibase_to_public_key_hex()`, `KeyPair` | Ed25519 key and signature helpers. |
| `AgentWallet`, `WalletCredential` | Encrypted key file and credential store. Not how agents hold identity. |
| `HelixError`, `codes` | Error base class and the error code constants. |

## `helix_langchain`

```bash
pip install "helixid-sdk-py[langchain]"
```

| Export | Purpose |
| --- | --- |
| `helix_id_tool_wrapper(tool, *, signer, audience, chain=None, cnf_jkt=None)` | Wrap a `langchain_core.tools.BaseTool`. `chain` may be a list or a callable read at every call. While the wrapped tool runs, the requests it sends can be signed with `sign_current_request()`. The tool's arguments are unchanged. |
| `sign_current_request(call)` | Inside a wrapped call: returns the MCP request with a fresh request proof (and the chain) in `params["_meta"]`. Raises outside a wrapped call. |
| `filter_tools_by_scope(tools, client, agent_did)` | Drop tools whose required scope the agent does not hold. Reads the scopes of the first active credential `client.list_vcs(subject_did=agent_did, status="active")` returns. |
| `HelixIDCallbackHandler` | A callback handler kept for observability. It signs nothing. |

```python
import requests
from langchain_core.tools import tool
from helix_langchain import helix_id_tool_wrapper, sign_current_request

@tool
def lookup_order(order_id: str) -> str:
    """Look up an order by id."""
    request = sign_current_request({"name": "lookup_order", "arguments": {"orderId": order_id}})
    res = requests.post(MCP_URL, json={"jsonrpc": "2.0", "id": 1, **request})
    return res.text

protected = helix_id_tool_wrapper(lookup_order, signer=signer, audience=service_did)
```

The signer is held in a context variable for the duration of the call, so nothing about identity appears in the tool's input or in the model's view.

`filter_tools_by_scope` reads the required scope from `tool.metadata["requiredScope"]` (or `"required_scope"`), then from a `required_scope` attribute. A tool with neither is kept.

:::note[Filter first, then wrap]
The wrapper copies the tool's `name`, `description` and `args_schema` only. Run `filter_tools_by_scope` on the original tools and wrap what is left; a wrapped tool no longer carries the scope metadata, so the filter would keep it. Filtering is a convenience for the model, not a security boundary: the service still verifies each request and enforces scopes.
:::

## `helix_mcp_middleware`

```bash
pip install "helixid-sdk-py[mcp-middleware]"
```

The gate for MCP servers. It identifies the caller (a KYA-OS agent, a HelixID OAuth or third-party OAuth token, or one of the service's own keys), checks the tool's scopes, records the decision, and lets the call through or refuses it. Tool arguments are never read for credentials.

### `HelixMcpGate` — the one-line gate

`HelixMcpGate` is an ASGI middleware in front of the MCP Streamable HTTP app. It has the same options as `helixMcpGate` in [`@helixid/mcp-middleware`](./mcp.md), in snake case.

```python
from helix_mcp_middleware import HelixMcpGate, LocalVerifierOptions

app = HelixMcpGate(
    mcp_app,  # the MCP Streamable HTTP app
    resource="https://orders.example.com/mcp",
    verifier=LocalVerifierOptions(service_did="did:web:orders.example.com"),
    tool_scopes={
        "lookup_order": ["orders:read"],
        "refund_order": ["orders:admin"],
    },
)
```

On Starlette or FastAPI, use `app.add_middleware(HelixMcpGate, resource=..., ...)`.

The gate verifies in the service's own process. The verifier resolves the agent's DID document and card, and checks the proof, the base visas and revocation status locally. The HelixID API is not asked per call.

| Option | Effect |
| --- | --- |
| `resource` | This server's MCP endpoint URL (required). Its path is gated, and the RFC 9728 metadata and `/.well-known/mcp` are served for it. |
| `verifier` | How agents' request proofs are verified: `LocalVerifierOptions(service_did=...)` or a `LocalVerifier` from `create_local_verifier()`. Not needed for an OAuth-only server. |
| `open_methods` | Methods that need no credential. Default `("initialize", "notifications/initialized", "tools/list")`. `[]` opens nothing. |
| `resource_scopes`, `prompt_scopes` | Per-resource and per-prompt scopes, deny by default. |
| `minimum_level` | The lowest Card level a KYA-OS call must reach. Default `L3`; `l3_minus_satisfies_l3` defaults to `True`. Per tool through `tools`. OAuth and legacy callers are not level-checked. |
| `tool_scopes` | Per-tool required scopes. Deny by default: a tool that is not a key is refused with `TOOL_NOT_PERMITTED`. An empty list allows any verified caller. |
| `tools` | Per-tool settings. `{"refund_order": {"require_delegation": True}}` makes that tool need a service visa: an agent's own base visas are not enough. `{"refund_order": {"credentials_required": True}}` keeps it for verified agents (`False` exempts it from the global setting). |
| `needs_authorization` | Answers a call whose service visa is missing with `needs_authorization` and a consent link, and verifies the retry that carries the resume token. Built with `create_needs_authorization(NeedsAuthorizationOptions(...))` (resume tokens are single use and live 600 s by default) and, for consent that starts at the service's own login, `create_service_login_consent(...)`. |
| `kyaos` | The KYA-OS runtime from `create_kyaos(KyaOsOptions(signer=...))`: signs the service's answers and adds the handshake tool. |
| `audit` | Left out, the gate builds its own audit (below). A dict or `GateAuditSettings` changes settings; `False` turns it off. |
| `well_known` | `/.well-known/mcp`, on whenever the DID is known. `False` turns it off. |
| `max_body_bytes`, `trust_proxy` | Default 1,000,000 and `False`. |
| `oauth` | One `OAuthIssuerOptions` or a list. Mutually exclusive with `validate_oauth_token`. |
| `validate_oauth_token` | Your own bearer validation. Return an `AuthResult` or a dict with `sub` and `scopes`; raise to reject. |
| `legacy` | `LegacyAuthOptions(validate, headers=None, default_scopes=None)`: the service's own keys, accepted while clients move over. |
| `credentials_required` | `True` keeps every gated method for verified agents (KYA-OS or HelixID OAuth). Default `False`. |
| `upgrade` | `{"message": ..., "url": ...}`: what a refused legacy or third-party OAuth caller is told. Default `DEFAULT_UPGRADE_MESSAGE`. |
| `authorization_servers` | The RFC 9728 metadata's authorization servers. Default: the issuer of each `helix_oauth()` entry. |

The full option list is in the package README.

#### Verifier defaults

The gate's `LocalVerifierOptions` and the SDK's core verifier (`helix_sdk.verifier`, also `kyaos.verifier`) have different defaults:

| Setting | `LocalVerifierOptions` (the gate) | `helix_sdk.verifier.VerifierOptions` |
| --- | --- | --- |
| `allow_own_authority` | `True`: an agent with no chain and no `responsibleParty` on its card gets the scopes of its base visas that are in the catalog. A tool with `require_delegation` still needs a chain. | `False` |
| `require_link_origin` | `True`: every service visa must carry `onBehalfOf` and `issuerType`. Pass `False` to read chains made before 4.0.0. | `False` |
| `trusted_issuers` | `"*"` | `"*"` (a seam) |
| `max_chain_length`, `skew_seconds`, `max_clock_skew_ms` | 10, 5, 120,000 | 10, 5, 120,000 |

The gate's other defaults: an in-memory nonce store (or the one `KYAOS_NONCE_STORE` names), a resolution fetch that allows only https to public addresses (5 s, 1 MiB), and a status cache with a 300 s TTL. The HelixID API is never asked per call.

`helixid_mcp_middleware(options)` and `async_helixid_mcp_middleware(options)` are the same check without the HTTP layer, for hosts that wire it in themselves. They take an `MCPMiddlewareOptions`.

### Credentials

| Where | Credential |
| --- | --- |
| `params._meta` of the MCP request (any transport, including stdio) | A HelixID agent's request proof, and its chain of service visas when it carries one |
| `Authorization: Bearer <token>` | OAuth access token (or, with `legacy`, one of the service's own keys) |
| `legacy.headers` (for example `x-api-key`) | The service's own key, with the `legacy` option |

Ambiguity is rejected, not resolved: two `Authorization` headers, or a key in its own header next to another credential, raise `CREDENTIAL_CONFLICT`.

### Audit

The gate sends audit by itself. There is no audit set-up step. It needs `HELIX_API_KEY` in the service's environment: this service's API key, tied to this service.

It sends to `https://api.helixid.dev` (`DEFAULT_HELIX_API_URL` replaces that address for local testing), and also to `HELIX_API_URL` when that is set to a different address, such as a self-hosted HelixID server. At startup the gate prints `HelixID: audit OK`, or the exact reason it is not; without `HELIX_API_KEY` or a service DID, audit is off and the reason is printed.

Delivery is `best-effort` by default: a failed write logs a warning (at most once per 30 s) and the tool call still runs. `audit={"delivery": "required"}` fails closed instead; `buffered` is the third mode. `GateAuditSettings` also takes `include_tool_names` (default `False`), `outbox_dir`, `startup_check` (default `True`).

### Stores

| Variable | Effect |
| --- | --- |
| `KYAOS_NONCE_STORE` | `memory` (default), `redis` or `dynamo`. A bad setting raises `NonceStoreConfigError`; a memory store with `ENV` or `NODE_ENV=production` logs a warning. |
| `KYAOS_REDIS_URL`, `KYAOS_NONCE_KEY_PREFIX` | Redis URL (required for `redis`), key prefix (default `kyaos:nonce:`). Needs the `redis` extra. |
| `KYAOS_DYNAMO_TABLE`, `KYAOS_DYNAMO_KEY_ATTRIBUTE`, `KYAOS_DYNAMO_TTL_ATTRIBUTE`, `KYAOS_DYNAMO_REGION`, `KYAOS_DYNAMO_ENDPOINT` | DynamoDB table (required for `dynamo`), key attribute (default `pk`), TTL attribute (default `expiresAt`). Needs the `dynamo` extra. |
| `KYAOS_RESUME_KEY_PREFIX` | Resume tokens follow `KYAOS_NONCE_STORE`; with Redis this is their prefix (default `kyaos:resume:`). There is no DynamoDB resume-token store: with `dynamo`, resume tokens are kept in memory and a warning is logged. |

### Errors

| Code | HTTP | Raised when |
| --- | --- | --- |
| `PROOF_MISSING` | 401 | No credential was sent. |
| `PROOF_INVALID` | 401 | The request proof was refused. The error carries the verifier's reason codes. |
| `PROOF_LEVEL_INSUFFICIENT` | 401 | The call verified below the tool's minimum Card level (`insufficient_user_authentication`). |
| `OAUTH_TOKEN_INVALID` | 401 | The bearer token was rejected, or bearer tokens are not accepted. |
| `LEGACY_KEY_INVALID` | 401 | `legacy.validate` did not know the key, and no OAuth issuer took it (`invalid_token`). |
| `CREDENTIALS_REQUIRED` | 401 | A legacy or third-party OAuth caller asked for a tool kept for verified agents: `CredentialsRequiredError`, with `upgrade` (`insufficient_user_authentication`). |
| `CREDENTIAL_CONFLICT` | 400 | Ambiguous credentials. |
| `INSUFFICIENT_SCOPE` | 403 | `ToolScopeError`, with `required_scope` and `required_scopes`. |
| `TOOL_NOT_PERMITTED` | 403 | The tool is not in `tool_scopes`. |
| `RESOURCE_NOT_PERMITTED`, `PROMPT_NOT_PERMITTED` | 403 | The resource or prompt is not in `resource_scopes` / `prompt_scopes`. |
| `NEEDS_AUTHORIZATION` | 403 | The agent has no service visa that covers the tool. With the KYA-OS runtime (`kyaos`), the challenge is instead a tool result signed with outcome `needs_authorization`. |
| `RESUME_REFUSED` | 403 | A retry's resume token or service visa was refused. |
| `KYAOS_REJECTED` | 400 | A KYA-OS session id that is unknown, expired or another agent's. |

`AuthorizationServerUnavailableError` means the OAuth server could not be reached or gave an unusable answer. It is a server fault, not a bad credential.

### OAuth

```python
from helix_mcp_middleware import HelixMcpGate, OAuthIssuerOptions

app = HelixMcpGate(
    mcp_app,
    resource="https://mcp.example.com/mcp",
    oauth=OAuthIssuerOptions(issuer="https://auth.example.com", audience="https://mcp.example.com/mcp"),
    tool_scopes={"lookup_order": ["orders:read"]},
)
```

`issuer` and `audience` alone are enough: the keys URL is read from the issuer's metadata on first use. JWTs are verified against the issuer's JWKS; opaque tokens are checked by RFC 7662 introspection.

| `OAuthIssuerOptions` field | Default | Effect |
| --- | --- | --- |
| `issuer` | required | Expected `iss`, matched exactly. |
| `audience` | required | Expected `aud`, a string or a list. |
| `jwks_uri` | `None` | Set it to skip discovery. |
| `introspection` | `None` | An `OAuthIntrospectionOptions`. Tokens are introspected. |
| `introspect_jwts` | `False` | Also introspect a JWT that passed its keys. Needs both `jwks_uri` and `introspection`. |
| `scope_claims` | `("scope", "scp")` | Claims that carry scopes; all are merged. |
| `algorithms` | RS, PS and ES 256-512, and EdDSA | Allowed JWS algorithms. `none` and HS* are never accepted. |
| `clock_tolerance_seconds` | `30.0` | Clock skew allowance. |
| `jwks_cache_ttl_seconds` | `600.0` | How long keys are cached. |
| `jwks_refetch_cooldown_seconds` | `30.0` | Minimum gap between refetches triggered by an unknown `kid`. |
| `require_access_token_type` | `False` | Require the JWT header `typ` to be `at+jwt`. |

`OAuthIntrospectionOptions(client_id, client_secret, endpoint=None, cache_ttl_seconds=60.0, allow_missing_audience=False)` holds this server's client credentials at the OAuth server. Left out, `endpoint` is read from the issuer's metadata.

With a list of issuers, a JWT is routed by its `iss` claim, and an issuer not in the list is refused without a network call. Only one issuer in the list may use introspection, because an opaque token names no issuer.

Provider presets return an `OAuthIssuerOptions`:

| Preset | Notes |
| --- | --- |
| `entra(tenant_id, audience)` | Microsoft Entra ID v2.0 tokens. `tenant_id` must be the directory GUID. Reads scopes from `scp` and `roles`. JWTs only. |
| `auth0(domain, audience)` | JWTs only. |
| `okta(domain, audience, authorization_server_id="default", introspection=None, introspect_jwts=False)` | A custom authorization server. The org authorization server is not supported. |
| `keycloak(base_url, realm, audience, introspection=None, introspect_jwts=False)` | The realm's client needs an audience mapper. |
| `helix_oauth(helix_url, resource, introspection=None, introspect_jwts=False)` | HelixID's own authorization server: keys from `<helix_url>/oauth/jwks.json`, EdDSA only, `typ: at+jwt` required. See below. |

### HelixID OAuth, your own keys and credentials required

The same as in [`@helixid/mcp-middleware`](./mcp.md#helixid-oauth-your-own-keys-and-credentials-required), in snake case; the model is in [MCP Access](../concepts/mcp-access.md). Every identified caller reaches the tool as a `HelixPrincipal` on `caller.principal` (also `principal_of(caller_dict)`; `principal_dict()` gives the camelCase form): `auth_method` (`kyaos`, `helix-oauth`, `oauth` or `legacy`), a stable `id`, `verified_agent`, `scopes`, and where they apply `agent_did`, `subject`, `issuer`, `client_id`, `credential_id`, `level`, `proof_assurance` and `legacy`. Every decision about an identified caller is audited with `authorization.verificationCode: auth:<method>`.

```python
from helix_mcp_middleware import HelixMcpGate, LegacyAuthOptions, LegacyPrincipal, create_helix_oauth_login, helix_oauth

resource = "https://orders.example.com/mcp"

def validate(credential):  # LegacyCredential(header, value, scheme); None = not one of yours
    key = keys.find(credential.value)
    return key and LegacyPrincipal(principal_id=key.account_id, scopes=key.scopes, label=key.name)

app = HelixMcpGate(
    mcp_app,
    resource=resource,
    tool_scopes=tool_scopes,
    oauth=helix_oauth(HELIX_API_URL, resource),                            # HelixID OAuth tokens
    legacy=LegacyAuthOptions(validate=validate, headers=["x-api-key"]),    # your own keys
    tools={"refund_order": {"credentials_required": True}},                 # verified agents only
    upgrade={"message": "Refunds need a verified agent: reconnect your app through HelixID."},
)

# The login page: Helix sends the browser to loginUrl?helix_authorization=<id>.
login = create_helix_oauth_login(HELIX_API_URL, service_did, signer)
authorization_id = login.authorization_id_of(str(request.url))   # after your own sign-in
redirect_to = login.complete(authorization_id, user_id).url        # Helix asks the user's consent next
```

A legacy validator may be `async` under `async_helixid_mcp_middleware` and `HelixMcpGate`. A validator that raises is a server fault, not a refusal. A HelixID OAuth agent missing a scope gets the ordinary `insufficient_scope` 403, never `needs_authorization`. A "credentials required" refusal is a 401 `insufficient_user_authentication` whose body carries `upgrade: {message, url?, authorization_servers}`, and is audited with reason `credentials_required`. A bad `upgrade` or `credentials_required` setting raises `ValueError` when the gate is built.

### HTTP responses and protected-resource metadata

`HelixMcpGate` serves the RFC 9728 metadata and answers refusals itself. Hosts that use the bare middleware have the same pieces:

| Export | Purpose |
| --- | --- |
| `protected_resource_metadata_url(resource)` | Where RFC 9728 puts the metadata: `/.well-known/oauth-protected-resource` plus the resource's path. |
| `build_protected_resource_metadata(resource, authorization_servers=None, scopes_supported=None, resource_name=None, resource_documentation=None)` | The JSON document to serve there. |
| `to_http_error_response(error, resource_metadata_url, proof=None, authorization_servers=None)` | Turn a gate error into an `HttpErrorResponse` (`status`, `headers`, `body`), or `None`. `authorization_servers` goes into a "credentials required" refusal's `upgrade`. |

`None` is returned for anything that is not about the caller's credentials, so a server fault is never reported as a 401.

## Sample: `examples/mcp_order_management`

An MCP server over Streamable HTTP behind `HelixMcpGate`. `initialize` and `tools/list` are open; every tool call is checked.

| Tool | Scope |
| --- | --- |
| `lookup_order` | `orders:read` |
| `refund_order` | `orders:admin` |

Run it from a checkout of the repository, on Python 3.10 or later:

```bash
pip install -e ".[mcp-middleware]" uvicorn
cd examples && DEMO_MODE=1 python -m mcp_order_management
```

`DEMO_MODE=1` accepts fixed bearer tokens, among them `demo-reader` (`orders:read`) and `demo-admin` (both scopes), and is refused unless `HOST` is a loopback address. In another terminal:

```bash
MCP=http://localhost:3700/mcp
H=(-H 'content-type: application/json' -H 'accept: application/json, text/event-stream')
CALL='{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"refund_order","arguments":{"orderId":"ORD-1001","reason":"damaged"}}}'

curl -i "${H[@]}" $MCP -d "$CALL"                                          # 401
curl -i "${H[@]}" -H 'authorization: Bearer demo-reader' $MCP -d "$CALL"   # 403 insufficient_scope
curl    "${H[@]}" -H 'authorization: Bearer demo-admin'  $MCP -d "$CALL"   # refunded
```

Set `SERVICE_DID` to this server's DID to accept HelixID agents. The sample's README lists every variable.

The same variables as the JavaScript sample turn on the other ways in: `HELIX_OAUTH_URL` (HelixID OAuth tokens, with no default; `HELIX_OAUTH_LOGIN_USERS` turns on the sample's own `/oauth/login` page, which needs `SERVICE_DID` and `SERVICE_SIGNING_KEY`), `LEGACY_API_KEYS` (a JSON object of the service's own keys, kept as sha256 digests; `LEGACY_API_KEY_HEADER`, default `x-api-key`) and `CREDENTIALS_REQUIRED_TOOLS` (comma-separated, or `*`; `UPGRADE_MESSAGE`, `UPGRADE_URL`).

The repository also has `examples/request_proof_demo.py`: an agent signs one MCP call and a service verifies it in-process; a replay, another body and another service are refused. It runs offline:

```bash
python examples/request_proof_demo.py
```

## Breaking changes

7.0.0: `auth_method` (on `AuthorizedCaller` and in audit events) now also takes `'helix-oauth'` and `'legacy'`; `AuthorizedCaller` gains `principal` and the new caller fields, so an equality check against a hand-built one needs `principal`; typed authorization evidence carries `verificationCode`. Nothing else changes unless you set `helix_oauth()`, `legacy` or `credentials_required`.

| Removed | Use instead |
| --- | --- |
| `sign_vp()`, `verify_vp()`, `VPBuilder` | There are no Verifiable Presentations. The agent signs each request with `kyaos.with_request_proof()`; the service verifies with `HelixMcpGate`. |
| `HELIX_VP_HEADER`, `helix_vp_headers()`, `read_helix_vp_header()`, `attach_helix_vp()` and the other `X-Helix-VP` helpers | There is no `X-Helix-VP` header. The proof rides in the MCP request's `_meta`. |
| `HelixClient.delegate_authority()`, the wallet's `delegate()` | `kyaos.hand_off()`: the agent signs the link itself. |
| `HelixClient.issue_service_delegation_grant()`, `HelixClient.get_agent_scopes()` | User consent: `kyaos.consent.call_with_consent()` (or `helix_transport`). `POST /v1/grants` is gone too. |
| `renew_consent_hop()`, `ConsentHopKeeper`, `renew_before` (4.0.0) | Nothing. A service visa is never renewed; when it ends the user is asked again. |
| `create_helix_consent()` (5.0.0) | `create_service_login_consent()`: consent starts at the service's own login. |
| `helix-custody` command (4.0.0) | `helix`. |
| `HelixClient.record_audit_event()`, `HelixClient.audit_sink()` (4.0.0) | Nothing. The gate sends audit by itself. |
| `check_scope()`, `require_scope()` | The gate's `tool_scopes`. |
| `create_helix_audit_sink()`, `create_helix_audit_reporter()` | Nothing. The gate sends audit by itself. |

Python SDK version numbers do not track the JavaScript SDK's.
