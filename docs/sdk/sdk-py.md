---
id: sdk-py
title: "helixid-sdk-py"
sidebar_label: Python SDK
sidebar_position: 2
description: The HelixID Python SDK — the signers, the per-request proof, HelixClient, and the LangChain, CrewAI and MCP middleware packages.
---

# `helixid-sdk-py`

The Python SDK. One distribution, four import packages. Install it in the agent, to sign each request, and in the service, to verify it. This page describes version 3.1.0.

```bash
pip install helixid-sdk-py
```

| Install | Adds | Python |
| --- | --- | --- |
| `pip install helixid-sdk-py` | `helix_sdk` (depends on `pynacl`, `cryptography`, `requests`) | 3.9+ |
| `pip install "helixid-sdk-py[langchain]"` | `langchain-core>=0.3` for `helix_langchain` | 3.10+ |
| `pip install "helixid-sdk-py[crewai]"` | `crewai>=1.0` for `helix_crewai` | 3.10+ |
| `pip install "helixid-sdk-py[mcp-middleware]"` | `mcp>=2.3,<3` (the MCP Python SDK) for `helix_mcp_middleware` | 3.10+ |
| `pip install "helixid-sdk-py[all]"` | All three of the above | 3.10+ |

:::note[The extras need Python 3.10]
The base package supports Python 3.9. Each extra's dependency carries a `python_version >= '3.10'` marker, so on 3.9 the extra installs nothing and importing `helix_langchain` or `helix_crewai` raises `ImportError`.
:::

| Import package | Purpose |
| --- | --- |
| `helix_sdk` | The signers, the request proof (`kyaos`), the verifier, `HelixClient`, `SessionManager`, errors. |
| `helix_langchain` | LangChain tool wrapper and scope filter. |
| `helix_crewai` | CrewAI tool wrapper and scope filter. See [CrewAI](../integrations/crewai.md). |
| `helix_mcp_middleware` | The gate for MCP servers: HelixID agents or OAuth bearer tokens, per-tool scopes, audit. |

The SDK is synchronous (built on `requests`). It mirrors [`@helixid/sdk-js`](./sdk-js.md): same names in snake case, same wire format.

## The model: the agent signs each request

An agent holds one `AgentIdentityCredential` and one `CapabilityAttestationCredential` per scope. They are published on its Entity Card (`card.json`), which is reachable from its DID document. The agent does not send them.

For each call, the agent signs a **request proof** with its key and puts it in the MCP request's `_meta`. The service verifies the proof in its own process and reads the agent's card itself.

## Signers

A signer is whatever holds the agent's key, or reaches it. Application code is the same for both kinds. Only the line that builds the signer differs.

### `HelixCustodialSigner` — Helix-held key (default)

HelixID keeps the key. The signer holds no key: each signature calls `POST /v1/agents/{did}/sign`.

```python
import os
from helix_sdk import HelixCustodialSigner

signer = HelixCustodialSigner(
    os.environ["AGENT_DID"],
    api_url="https://api.helixid.dev",
    api_key=os.environ["HELIX_API_KEY"],  # this agent's API key
)
```

The constructor is `HelixCustodialSigner(did, api_url=None, kid=None, subject="agent", admin_api_key=None, api_key=None)`. An API key is tied to one agent: it can only sign for that agent. Against a self-hosted server, pass `admin_api_key` instead.

### `EnvSigner` — own key

The agent holds its key. The signer reads it from an environment variable at each signature and never keeps it.

```python
import os
from helix_sdk import kyaos

signer = kyaos.EnvSigner(os.environ["AGENT_DID"])  # key in HELIX_SIGNING_KEY
```

The constructor is `EnvSigner(did, kid=None, env_var="HELIX_SIGNING_KEY")`.

An agent that holds its own key is enrolled with [`helix init`](./cli.md#onboarding-an-agent-that-holds-its-own-key). For Python-only hosts the package installs `helix-custody init` and `helix-custody activate`, which take the same options; the same steps are the functions `helix_init` and `activate_agent`.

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

`with_request_proof(call, signer, *, audience, chain=None)` takes a tool call (`{"name", "arguments"}`) or a JSON-RPC request (`{"method", "params"}`) and returns `{"method", "params"}` with the proof in `params["_meta"]`. The call is a normal MCP JSON-RPC `tools/call`, POSTed to the service's `/mcp`.

| Argument | Purpose |
| --- | --- |
| `audience` | The service's DID. Required. The proof is valid at that service only. |
| `chain` | The grant the agent acts under: the delegation chain, root to leaf. Leave it out when the agent acts on its own attestations. |

A proof is bound to one request body and one service. It carries a nonce and lives 60 seconds at most. Sign a fresh one for every call; the verifier refuses a proof it has already seen.

## When the service answers `needs_authorization`

An agent with a DID but no grant for a tool gets `needs_authorization` instead of a result, with a consent link and a resume token. The user opens the link and approves. The agent then retries with the resume token.

`kyaos.handle_needs_authorization()` checks the answer before the link is shown to anyone, and `kyaos.retry_with_resume()` sends the retry.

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
| `HelixClient(api_key=...)` | An API key for the hosted HelixID API, sent as a bearer token. `base_url` defaults to `https://api.helixid.dev` when omitted; pass it to override. |

`HELIX_API_URL` is not read from the environment (since 1.0.0); pass the URL yourself.

| Method | Purpose |
| --- | --- |
| `create_did(subject_type, domains=None)` | Generate a keypair locally and call `POST /v1/dids`. Returns `did`, `didDocument`, `hederaTransactionId`, `keyPair`. Not used for agents. |
| `resolve_did(did, live=False)` | Resolve a DID through the API. |
| `add_service_endpoint(did, endpoint)` / `remove_service_endpoint(did, endpoint_id)` | Add or remove a DID service endpoint. |
| `deactivate_did(did, reason)` | Deactivate a DID. |
| `create_service(...)` | `POST /v1/services`. Creates a service. |
| `issue_vc(**options)` | `POST /v1/vcs`. |
| `get_vc(vc_id)` | Fetch VC details. |
| `list_vcs(subject_did=None, status=None, limit=None)` | List VC summaries. |
| `revoke_vc(vc_id)` | `POST /v1/vcs/:vcId/revoke`. |
| `renew_vc(vc_id, privilege_scopes=None, expires_in_seconds=None)` | Renew a VC with optional overrides. |
| `register_vc(vc)` | `POST /v1/vcs/register`. Registers a credential signed outside the server. |
| `check_vc_status(vc)` | Returns the status string from `GET /v1/vcs/:vcId/status`. |
| `get_status_list(list_id)` | Fetch a status list credential. |
| `create_status_list(**options)` | `POST /v1/status-list`. |
| `get_audit_log(...)` | Read the audit log, one page at a time. |
| `onboard_agent(enrollment_token, domains=None)` | `POST /v1/onboard`. Redeems an enrollment token. Agents are normally created in the console or with `helix init` instead. |
| `request_user_challenge(user_did)` / `verify_user_challenge(challenge_id, signature)` | Request and answer a user-verification challenge. |
| `fetch_session_public_key()` / `verify_session_token(token, public_key_hex)` | Fetch the API's session public key, and verify a session token against it. |

Grants have no client method yet. Call the routes directly: `POST /v1/grants`, `POST /v1/grants/:id/hops`, `DELETE /v1/grants/:id`. See [Delegation & Grants](../concepts/delegation.md).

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
| `helix_id_tool_wrapper(tool, *, signer, audience, chain=None)` | Wrap a `langchain_core.tools.BaseTool`. While the wrapped tool runs, the requests it sends can be signed with `sign_current_request()`. The tool's arguments are unchanged. |
| `sign_current_request(call)` | Inside a wrapped call: returns the MCP request with a fresh request proof (and the chain) in `params["_meta"]`. Raises outside a wrapped call. |
| `filter_tools_by_scope(tools, client, agent_did)` | Drop tools whose required scope the agent does not hold. |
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

The gate for MCP servers. It identifies the caller, checks the tool's scopes, records the decision, and lets the call through or refuses it. Tool arguments are never read for credentials.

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

The gate verifies in the service's own process. The verifier resolves the agent's DID document and card, and checks the proof, the attestations and revocation status locally. The HelixID API is not asked per call.

| Option | Effect |
| --- | --- |
| `resource` | This server's MCP endpoint URL. Its path is gated, and the RFC 9728 metadata is served for it. |
| `verifier` | How agents' request proofs are verified: `LocalVerifierOptions(service_did=...)`. Not needed for an OAuth-only server. |
| `tool_scopes` | Per-tool required scopes. Deny by default: a tool that is not a key is refused with `TOOL_NOT_PERMITTED`. An empty list allows any verified caller. |
| `tools` | Per-tool settings. `{"refund_order": {"require_delegation": True}}` makes that tool need a grant: an agent's own attestations are not enough. |
| `needs_authorization` | Answers a call whose grant is missing with `needs_authorization` and a consent link, and verifies the retry that carries the resume token. |
| `oauth` | One `OAuthIssuerOptions` or a list. Mutually exclusive with `validate_oauth_token`. |
| `validate_oauth_token` | Your own bearer validation. Return an `AuthResult` or a dict with `sub` and `scopes`; raise to reject. |

The full option list is in the package README.

`helixid_mcp_middleware(options)` and `async_helixid_mcp_middleware(options)` are the same check without the HTTP layer, for hosts that wire it in themselves. They take an `MCPMiddlewareOptions`.

### Credentials

| Where | Credential |
| --- | --- |
| `params._meta` of the MCP request (any transport, including stdio) | A HelixID agent's request proof, and its grant when it carries one |
| `Authorization: Bearer <token>` | OAuth access token |

Ambiguity is rejected, not resolved: two `Authorization` headers raise `CREDENTIAL_CONFLICT`.

### Audit

The gate sends audit by itself. There is no audit set-up step. It needs `HELIX_API_KEY` in the service's environment: an API key for this service, which can only write audit for this service.

It sends to `https://api.helixid.dev`, and also to `HELIX_API_URL` when that is set to a different address, such as a self-hosted HelixID server. A failed audit write logs a warning and the tool call still runs. At startup the gate prints `HelixID: audit OK`, or the exact reason it is not.

### Errors

| Code | HTTP | Raised when |
| --- | --- | --- |
| `PROOF_MISSING` | 401 | No credential was sent. |
| `PROOF_INVALID` | 401 | The request proof was refused. The error carries the verifier's reason codes. |
| `OAUTH_TOKEN_INVALID` | 401 | The bearer token was rejected, or bearer tokens are not accepted. |
| `CREDENTIAL_CONFLICT` | 400 | Ambiguous credentials. |
| `INSUFFICIENT_SCOPE` | 403 | `ToolScopeError`, with `required_scope` and `required_scopes`. |
| `TOOL_NOT_PERMITTED` | 403 | The tool is not in `tool_scopes`. |

`AuthorizationServerUnavailableError` means the authorization server could not be reached or gave an unusable answer. It is a server fault, not a bad credential.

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

`OAuthIntrospectionOptions(client_id, client_secret, endpoint=None, cache_ttl_seconds=60.0, allow_missing_audience=False)` holds this server's client credentials at the authorization server. Left out, `endpoint` is read from the issuer's metadata.

With a list of issuers, a JWT is routed by its `iss` claim, and an issuer not in the list is refused without a network call. Only one issuer in the list may use introspection, because an opaque token names no issuer.

Provider presets return an `OAuthIssuerOptions`:

| Preset | Notes |
| --- | --- |
| `entra(tenant_id, audience)` | Microsoft Entra ID v2.0 tokens. `tenant_id` must be the directory GUID. Reads scopes from `scp` and `roles`. JWTs only. |
| `auth0(domain, audience)` | JWTs only. |
| `okta(domain, audience, authorization_server_id="default", introspection=None, introspect_jwts=False)` | A custom authorization server. The org authorization server is not supported. |
| `keycloak(base_url, realm, audience, introspection=None, introspect_jwts=False)` | The realm's client needs an audience mapper. |

### HTTP responses and protected-resource metadata

`HelixMcpGate` serves the RFC 9728 metadata and answers refusals itself. Hosts that use the bare middleware have the same pieces:

| Export | Purpose |
| --- | --- |
| `protected_resource_metadata_url(resource)` | Where RFC 9728 puts the metadata: `/.well-known/oauth-protected-resource` plus the resource's path. |
| `build_protected_resource_metadata(resource, authorization_servers=None, scopes_supported=None, resource_name=None, resource_documentation=None)` | The JSON document to serve there. |
| `to_http_error_response(error, resource_metadata_url)` | Turn a gate error into an `HttpErrorResponse` (`status`, `headers`, `body`), or `None`. |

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

The repository also has `examples/request_proof_demo.py`: an agent signs one MCP call and a service verifies it in-process; a replay, another body and another service are refused. It runs offline:

```bash
python examples/request_proof_demo.py
```

## Breaking changes

| Removed | Use instead |
| --- | --- |
| `sign_vp()`, `verify_vp()`, `VPBuilder` | There are no Verifiable Presentations. The agent signs each request with `kyaos.with_request_proof()`; the service verifies with `HelixMcpGate`. |
| `HELIX_VP_HEADER`, `helix_vp_headers()`, `read_helix_vp_header()`, `attach_helix_vp()` and the other `X-Helix-VP` helpers | There is no `X-Helix-VP` header. The proof rides in the MCP request's `_meta`. |
| `delegate_authority()`, `issue_service_delegation_grant()`, `get_agent_scopes()` | The grant routes: `POST /v1/grants`, `POST /v1/grants/:id/hops`. |
| `check_scope()`, `require_scope()` | The gate's `tool_scopes`. |
| `create_helix_audit_sink()`, `create_helix_audit_reporter()` | Nothing. The gate sends audit by itself. |

Python SDK version numbers do not track the JavaScript SDK's.
