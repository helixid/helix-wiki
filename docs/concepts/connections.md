---
id: connections
title: Connections
sidebar_label: Connections
sidebar_position: 8
description: How the hosted service lets an agent use a user's third-party account, such as GitHub, through a service visa the user approves and a fresh token on every use.
---

# Connections

A **connection** lets an agent use one of its user's accounts at a third-party API — GitHub, for example — on that user's behalf. The user connects the account for the agent once. After that, each time the agent needs the API it asks HelixID for a token, and HelixID decides again whether to give one.

The agent never sees HelixID's client secret and never stores the user's upstream token.

:::info[Hosted service only]
Connections run on the hosted service (`api.helixid.dev`). The open-source server (`helixid`) has no connection routes.
:::

## Connect GitHub

**What you need.** Only an agent. You don't need a service of your own, a service API key or a request-proof gate.

GitHub is connected through Helix's GitHub App (the `github-app` connector). Every token is narrowed to the repositories and permissions the user allowed. Besides the code, an agent can ask for pull requests, issues, CI results and workflow files: see [What an agent can ask for](#what-an-agent-can-ask-for).

1. **Create the agent** in the [console](https://app.helixid.dev), and take its DID and API key.
2. **Add GitHub to the agent.** On the agent's page, under **Connectors**, choose **Add to this agent** on GitHub, then **Read only** or **Read and write**, and under **Also allow** anything else the agent needs, such as **Pull requests**. This gives the agent the base visas it needs. You don't type any scope.
3. **Set the environment:** `HELIX_AGENT_DID` and `HELIX_API_KEY`.
4. **Run the code below.** The first run prints a link for the user. The user opens it, approves on Helix's page, signs in at GitHub and installs Helix's GitHub App on the repository, all in the same browser. A second run says "Already connected" and goes straight on.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { HelixCustodialSigner, kyaos } from '@helixid/sdk-js'

// Reads HELIX_AGENT_DID and HELIX_API_KEY.
const signer = new HelixCustodialSigner()
const connections = kyaos.connections.createConnectionsClient({ helixUrl: 'https://api.helixid.dev', signer })
const appUserId = 'u_42' // your app's own id for the person
const scope = kyaos.connections.repoScope('read', 'octo-org/website')

// 1. Ask. Helix answers with a link for the user, or says they are already connected.
const started = await connections.connect({ connector: 'github-app', scopes: [scope], appUserId })
if (started.outcome === 'already_connected') console.log('Already connected')
else console.log(`Open ${started.authorizationUrl} to connect your GitHub`)

// 2. Wait while the user approves. Already connected, it returns at once.
const connection = await connections.waitUntilActive(started)

// 3. Get a token each time you need one, naming its scope. Don't store it.
const { accessToken } = await connections.getToken({ connection: connection.id }, { scope: [scope] })

// 4. Use it. GitHub refuses anything outside octo-org/website, read only.
const readme = await fetch('https://api.github.com/repos/octo-org/website/readme', {
  headers: { authorization: `Bearer ${accessToken}`, accept: 'application/vnd.github.raw' },
})
```

</TabItem>
<TabItem value="py" label="Python">

```python
import requests
from helix_sdk import HelixCustodialSigner, kyaos

# Reads HELIX_AGENT_DID and HELIX_API_KEY.
signer = HelixCustodialSigner()
connections = kyaos.connections.create_connections_client("https://api.helixid.dev", signer)
app_user_id = "u_42"  # your app's own id for the person
scope = kyaos.connections.repo_scope("read", "octo-org/website")

# 1. Ask. Helix answers with a link for the user, or says they are already connected.
started = connections.connect("github-app", [scope], app_user_id=app_user_id)
if started["outcome"] == "already_connected":
    print("Already connected")
else:
    print(f"Open {started['authorizationUrl']} to connect your GitHub")

# 2. Wait while the user approves. Already connected, it returns at once.
connection = connections.wait_until_active(started)

# 3. Get a token each time you need one, naming its scope. Don't store it.
token = connections.get_token(connection=connection["id"], scope=[scope])

# 4. Use it. GitHub refuses anything outside octo-org/website, read only.
readme = requests.get(
    "https://api.github.com/repos/octo-org/website/readme",
    headers={"authorization": f"Bearer {token.access_token}", "accept": "application/vnd.github.raw"},
    timeout=30,
)
```

</TabItem>
</Tabs>

### The starter

A runnable starter, under 50 lines, is in [`examples/connect-github`](https://github.com/helixid/helix-sdk-js/tree/main/examples/connect-github) in `helix-sdk-js`. It runs on the published `@helixid/sdk-js` 4.0.0. It connects one repository, clones it with [`gitEnv`](#use-the-token-with-git-and-gh), and prints a refusal with its fix link:

```javascript
// Connect a user's GitHub through Helix, then clone one repository with a token Helix mints.
// Env: HELIX_AGENT_DID and HELIX_API_KEY (from the console), REPO (owner/repo), APP_USER_ID.
import { execFileSync } from 'node:child_process';
import { HelixCustodialSigner, kyaos } from '@helixid/sdk-js';

const { connections } = kyaos;
const repo = process.env.REPO ?? 'octo-org/website';
const appUserId = process.env.APP_USER_ID ?? 'u_42'; // your app's own id for the person
const helix = connections.createConnectionsClient({
  helixUrl: process.env.HELIX_API_URL ?? 'https://api.helixid.dev',
  signer: new HelixCustodialSigner(), // reads HELIX_AGENT_DID and HELIX_API_KEY
});
const scope = connections.repoScope('read', repo);

try {
  // 1. Ask for read access to one repository. Already connected: no link, nothing for the user to do.
  const started = await helix.connect({ connector: 'github-app', scopes: [scope], appUserId });
  if (started.outcome === 'already_connected') console.log('Already connected.');
  else console.log(`Open this link to connect GitHub (until ${started.expiresAt}):\n  ${started.authorizationUrl}`);

  // 2. Wait while the user approves on Helix and signs in at GitHub.
  const connection = await helix.waitUntilActive(started);

  // 3. One getToken per action. The token goes to git in a per-command header: never in a URL, a file or a log.
  const { accessToken } = await helix.getToken({ connection: connection.id }, { scope: [scope] });
  const env = { ...process.env, ...connections.gitEnv(accessToken) };
  execFileSync('git', ['clone', '--depth=1', `https://github.com/${repo}.git`], { stdio: 'inherit', env });
  console.log(`Cloned ${repo} as ${connection.account?.login ?? 'the user'}.`);
} catch (error) {
  if (!(error instanceof connections.ConnectionFlowError)) throw error;
  // A refusal says why, and where the agent's owner fixes it in the console.
  console.error(`Helix refused: ${error.message} (${error.helixCode ?? error.reason})`);
  if (error.fixUrl) console.error(`Fix it here: ${error.fixUrl}`);
  process.exitCode = 1;
}
```

To check a connection with no code at all, use [`helix connect`](#from-the-command-line).

## What a connection is

`appUserId` is your app's own id for the person. Helix doesn't create an account for them, it only remembers which GitHub account they linked.

A connection is that link: one person, through your agent, to one account at one **connector** (the third-party API), with the access they approved. It rests on two things, and every use checks both:

- **A service visa the user approved.** When the user connects, HelixID issues a service visa (a grant, `DelegationCredential`) for the access the user kept, signed with a key HelixID keeps for that user. It lasts 365 days by default.
- **The agent's base visas.** The agent's own account must have given it a base visa (a capability attestation, `CapabilityAttestationCredential`) for the matching scope. Adding a connector to the agent in the console does this. HelixID checks it when the connection starts, when the user approves, and on every token request. If the owner takes it away, the next token request is refused.

One person can connect several accounts at one connector; a `label` tells them apart (default `default`). Asking for more later — write after read, pull requests after code, another repository — gives a link that replaces the earlier connection once the user approves it: see [Asking for more than the connection covers](#asking-for-more-than-the-connection-covers).

`userRef` (connections) and `forUser` (consent) are the earlier names of `appUserId`. They still work. Given together with `appUserId`, they must have the same value. The SDKs also sign `userRef` with the same value next to `appUserId`, so a Helix server from before `appUserId` reads the person too.

## Connectors

Which connectors a deployment runs is listed at `GET /v1/connectors`, with each one's display name and scopes in words, and no secrets. A Helix operator adds and turns on connectors on the console's **Operator** page. An agent can use a connector once its account owner has added it to that agent (see [In the console](#in-the-console)). There are two kinds.

### GitHub (`github-app`)

"GitHub" always means Helix's GitHub App, the `github-app` connector. Helix uses no GitHub OAuth App.

Connecting takes two steps at GitHub: the user signs in to GitHub, then installs Helix's GitHub App on the repositories the agent asked for. HelixID keeps the installation.

The agent never gets a long-lived GitHub token. On every token request HelixID mints a fresh installation token narrowed to exactly the repositories and the permissions asked for, so GitHub itself refuses anything outside them: a read token cannot push, and a code token cannot open a pull request. Installation tokens last an hour. HelixID keeps them sealed until then, so a disconnect can revoke them at GitHub.

#### What an agent can ask for

A scope is `<kind>:<level>:<owner>/<repo>`, one repository and one permission each. `githubScope(kind, level, 'owner/repo')` (`github_scope(kind, level, "owner/repo")` in Python) builds them. `repoScope()` (`repo_scope()`) still builds the code scope.

| Scope | What the token can do | GitHub permission on the token |
| --- | --- | --- |
| `repo:read:o/r` | Read code: clone and fetch, no push | Contents: read |
| `repo:write:o/r` | Read and push code | Contents: write |
| `pulls:read:o/r` | Read pull requests | Pull requests: read |
| `pulls:write:o/r` | Open and update pull requests | Pull requests: write |
| `issues:read:o/r` | Read issues | Issues: read |
| `issues:write:o/r` | Open, edit and comment on issues | Issues: write |
| `checks:read:o/r` | See CI results | Checks: read and Commit statuses: read |
| `workflows:write:o/r` | Change GitHub Actions workflow files (`.github/workflows`) | Workflows: write |

Every token also gets Metadata: read, which GitHub always needs. `checks` is read only and `workflows` is write only. Any other kind or level is not a scope: the SDKs throw `invalid_scope` before sending anything, and Helix refuses it with `400 invalid_scope`.

**Write covers read** of the same kind in the same repository (owner and repo compared without case). A connection the user approved for `repo:write` serves `repo:read` requests too, and a read request gets a read-only token. **One kind never covers another**: a connection for `repo:write` cannot open a pull request. That needs `pulls:write`.

#### The agent's base visas

The agent's owner gives it base visas by adding GitHub on the agent's page. Each option issues `github:<kind>:<level>`. A write option issues both the read and the write base visa, as code always has:

| Console option | Base visas |
| --- | --- |
| **Read only** (code) | `github:repo:read` |
| **Read and write** (code) | `github:repo:read`, `github:repo:write` |
| **Pull requests** | `github:pulls:read`, `github:pulls:write` |
| **Issues**, read | `github:issues:read` |
| **Issues**, read and write | `github:issues:read`, `github:issues:write` |
| **CI results** | `github:checks:read` |
| **Workflow files** (only with **Read and write**) | `github:workflows:write` |

The rule: `<kind>:read:o/r` needs `github:<kind>:read` or `github:<kind>:write`, and `<kind>:write:o/r` needs `github:<kind>:write`. An owner may still type these base visas by hand instead.

**A token names its scope.** Every token request names the scope it is for, such as `repo:read:acme/api`: Helix never picks one. Without a scope the SDKs throw `scope_required` ("Name the scope, e.g. repo:read:owner/repo") and send nothing, and Helix refuses the request with `400 invalid_scope`.

**One set of permissions per token.** GitHub gives a token one set of permissions for every repository it names. So one token request must ask for the same kind:level pairs on every repository it names, and one level of each kind. Otherwise it is refused with `400 invalid_scope`, "Ask for one set of permissions per token: …", followed by what each repository asked. For example, `repo:read` and `repo:write` together go in separate requests; so do `repo:write` on one repository and `pulls:write` only on another. `repo:write` with `pulls:write`, on each repository named, is one token.

All repositories of one connection must belong to one GitHub account.

#### The GitHub App's permissions

Helix's GitHub App must hold every permission a token may ask for. Whoever owns the App (the Helix operator, for an enterprise install) adds these on the App's settings page at GitHub, under **Permissions**:

| App permission | Access | For |
| --- | --- | --- |
| Contents | Read and write | code |
| Metadata | Read | every token |
| Pull requests | Read and write | `pulls` |
| Issues | Read and write | `issues` |
| Checks | Read | `checks` |
| Commit statuses | Read | `checks` |
| Workflows | Read and write | `workflows` |

When the App gains a permission, GitHub asks the owner of each account or organization where it is installed to accept it. Until they do, a token that needs it is refused with `upstream_permission_missing`: see [Refusals and fix links](#refusals-and-fix-links).

### OAuth 2.0 connectors (`oauth2`)

Any OAuth 2.0 service can be added as a connector: an operator enters its endpoints, client and a list of scopes with labels. For these, a token request returns the user's own upstream access token, which HelixID refreshes shortly before it expires. A scope `<s>` needs a base visa for `<connector id>:<s>` — for example `google:openid`. The owner adds such a connector to an agent by ticking scopes from its list.

## Asking again: what `connect` answers

`connect` answers with an `outcome`:

| `outcome` | When | What you do |
| --- | --- | --- |
| `link_created` | A new link. | Show `authorizationUrl` to the user. |
| `link_reused` | A link for the same request (connector, person, label, scopes and return URL) is still waiting, with at least 2 minutes left (or half its lifetime, if shorter). | Nothing new: you get the same `authorizationUrl` again, so asking twice never sends the user two links. A link closer to expiry is replaced by a new one. |
| `already_connected` | An active connection already covers everything you asked (a write connection covers read). | Nothing. There is no link and nothing for the user to do. |

So an agent can call `connect` every time it starts. `waitUntilActive` (`wait_until_active`) takes `connect`'s result and returns at once when it was `already_connected`.

### Asking for more than the connection covers

Before, an agent whose user had connected GitHub for write could push but could not open a pull request: GitHub answered "Resource not accessible by integration", because the token carried the code permission only. Asking again for the same access said `already_connected`, with no way to add more. Now the agent asks for the new permission, and gets a link that replaces the connection.

When no active connection covers everything asked, but the user has a live one for the same agent, connector, person and label, `connect` answers `link_created` (or `link_reused` for the same waiting request) with two more fields:

- `missingScopes` (`missing_scopes` in Python): the asked scopes that connection does not cover.
- `replaces`: that connection's id.

The link asks for that connection's scopes and the new ones together, without repeats; where both name the same kind on the same repository, the higher level is kept. The earlier scopes are carried over only while the agent's base visa still allows them. The asked scopes are checked against the base visa as usual.

- **Approved:** the new connection becomes active, and the one it replaces is revoked at once — its service visa, its live tokens, status `revoked` — audited as "replaced by `<new id>`".
- **Declined, or the link expires:** the earlier connection stays as it was.

For GitHub, a connection holds one GitHub account's repositories. Asking for a repository of another account gives a plain new link, without `replaces`, and the two connections stay side by side.

An older SDK ignores the two fields and sees a plain `link_created`. A Helix server from before this sends neither.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
const scopes = [
  kyaos.connections.repoScope('write', 'acme/api'),
  kyaos.connections.githubScope('pulls', 'write', 'acme/api'),
]
const started = await connections.connect({ connector: 'github-app', scopes, appUserId })
if (started.outcome !== 'already_connected' && started.replaces) {
  console.log(`Your GitHub connection does not cover: ${kyaos.connections.scopesInWords(started.missingScopes ?? [])}`)
}
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_sdk.connections import github_scope, repo_scope

scopes = [repo_scope("write", "acme/api"), github_scope("pulls", "write", "acme/api")]
started = connections.connect("github-app", scopes, app_user_id=app_user_id)
if started.get("replaces"):
    print(f"Your current connection does not cover {started['missing_scopes']}; approve the new link")
```

</TabItem>
</Tabs>

`describeScope(scope)` says one scope in words, as the consent page does ("Open and update pull requests in acme/api"), and `scopesInWords(scopes)` says several, joined with "; " (JavaScript).

**An abandoned link** — one nobody finishes — expires after 10 minutes. Any GitHub token it picked up on the way is revoked at GitHub and deleted. A background sweep expires such links even when nobody asks about them again.

## Return URL

Pass `returnUrl` (`return_url` in Python) to `connect` to send the user back to your app after they approve or decline. Helix sends them there with `?connection=<id>&status=active` (or `status=denied`). Confirm with `status(id)`: don't trust the query string. Without a return URL, the user stays on Helix's page and the agent polls with `waitUntilActive`.

The return URL must exactly match one of the agent's **allowed return URLs**, which the owner lists on the agent's page in the console. This stops the link being used to send people to any site. The rules:

- at most 20 per agent;
- `https`, or `http` on `localhost`, `127.0.0.1` or `[::1]` for local development;
- no user name or password in the URL, no `#fragment`, at most 2048 characters.

A return URL that is not on the list is refused with `400 return_url_not_allowed`, with a fix link to the agent's page. Helix checks the list again when it sends the user back: a URL removed from it since gets Helix's own page instead.

## What the user sees

The agent shows the user the link it was given. It opens HelixID's page **Connect your `<connector>` account**. The page names the agent and lists what it asks for:

- **Each repository's code** (or, for other connectors, each scope) is a ticked checkbox. The user can untick any of them.
- **Code asked for write** offers **Read and push** or **Read only**, so the user can lower it. Lowering it also leaves out workflow files for that repository, since they need code write.
- **Each other permission** is one ticked line in words: "Open and update pull requests in o/r", "Read pull requests in o/r", "Open, edit and comment on issues in o/r", "Read issues in o/r", "See CI results (checks and commit statuses) in o/r", "Change GitHub Actions workflow files in o/r".
- **At least one item must stay ticked.** With none ticked, **Continue** counts as **Decline**.

The service visa and the connection get exactly what the user kept. The agent asks once for read and write, and the user keeps it or lowers it. The page also says when the link expires, in minutes and as a UTC time.

**A link that replaces a connection** says so above the list: "`<Agent>` already has access through an earlier approval. It now also asks for: …", naming the new items. Each item has a small **already shared** or **new** mark, and every item stays tickable. Below the list the page says that **Continue** replaces the earlier approval with this one, and **Decline** keeps the earlier one as it is.

**The same browser, from start to end.** Opening the link ties the connection to that browser. Continue, Decline, the GitHub App install step and the return from GitHub must all happen in it. Anywhere else, the user sees a page titled **Open the link in the same browser** (`403 connection_browser_mismatch`), which asks them to open the agent's link again in that browser and go on from there. Opening the link again in another browser moves it there. A form sent from another site is refused with `403 connection_cross_site`. This way the link alone, which the agent also holds, cannot approve anything.

**Continue** sends the user to the connector's own sign-in. For GitHub, HelixID then checks that the App's installation covers every repository kept. When it does not yet, HelixID shows a page listing the missing repositories with a link to install or configure the App on GitHub ("Pick only these repositories"); the user comes back and presses **Continue** again.

## Refusals and fix links

A refusal is a `ConnectionFlowError` with Helix's code in `helixCode` (`helix_code` in Python). When the agent's owner can fix it in the console, the refusal carries a link there, in `fixUrl` (`fix_url`):

| Refusal | Code | The link goes to |
| --- | --- | --- |
| The agent's base visas lack the scope | `capability_missing` | The agent's Connectors section, at that connector |
| The agent was revoked | `agent_inactive` | The agent's page |
| The connection was revoked | `connection_inactive`, `grant_revoked` | **Linked accounts**, filtered to the agent |
| The account's email is not verified | `EMAIL_NOT_VERIFIED` | The verify-email page |
| The return URL is not allowed | `return_url_not_allowed` | The agent's page |
| Helix's GitHub App was not given a permission the token needs (`403`) | `upstream_permission_missing` | The App's installation settings on GitHub |

**`upstream_permission_missing`.** The App gained a permission (for example Pull requests), and the owner of the account or organization where it is installed has not accepted it yet. GitHub refuses the token, and Helix says so: "The HelixID GitHub App on `<account>` has not been given Pull requests (write) yet: the account owner accepts the new permission on GitHub". The fix link goes to the installation's settings page, where that owner accepts it: `https://github.com/settings/installations/<id>` for a user account, `https://github.com/organizations/<login>/settings/installations/<id>` for an organization. Show it to whoever owns that GitHub account. If the App itself lacks the permission, its owner adds it first: see [The GitHub App's permissions](#the-github-apps-permissions). A token for a repository the installation does not cover is a different refusal, `upstream_repository_unavailable`.

Other refusals of the token request include `400 invalid_scope`, for a request that names no scope or a scope the connector does not have.

Show a console link to the agent's owner, not to the person using the agent.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
try {
  await connections.getToken({ connection: connection.id }, { scope: [scope] })
} catch (error) {
  if (!(error instanceof kyaos.connections.ConnectionFlowError)) throw error
  console.error(`Helix refused: ${error.message} (${error.helixCode ?? error.reason})`)
  if (error.fixUrl) console.error(`Fix it here: ${error.fixUrl}`)
}
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_sdk.errors import ConnectionFlowError

try:
    connections.get_token(connection=connection["id"], scope=[scope])
except ConnectionFlowError as error:
    print(f"Helix refused: {error.message} ({error.helix_code or error.reason})")
    if error.fix_url:
        print(f"Fix it here: {error.fix_url}")
```

</TabItem>
</Tabs>

A refusal the owner can't fix in the console, such as a declined or expired link, carries no link.

## Use the token with `git` and `gh`

Get one token per action (`getToken` / `get_token`), and never reuse it.

- **`git`:** pass the token as a per-command HTTP header, never in the remote URL or `.git/config`.
- **`gh`:** pass it as `GH_TOKEN`.
- **The GitHub API:** send `Authorization: Bearer <token>`.

`kyaos.connections.gitEnv(token)` (`git_env(token)` in Python) returns the environment for both `git` and `gh`. It sets `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_0` and `GIT_CONFIG_VALUE_0`, so if your environment already passes git config through those variables, merging it replaces them:

| Variable | Value |
| --- | --- |
| `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_0`, `GIT_CONFIG_VALUE_0` | A per-command `http.https://github.com/.extraheader` that carries the token |
| `GIT_TERMINAL_PROMPT` | `0`, so a refused token fails instead of prompting |
| `GH_TOKEN` | The token, for `gh` |

Merge it over your own environment for one command:

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
import { execFileSync } from 'node:child_process'

const { accessToken } = await connections.getToken({ connection: connection.id }, { scope: [scope] })
const env = { ...process.env, ...kyaos.connections.gitEnv(accessToken) }
execFileSync('git', ['clone', 'https://github.com/octo-org/website.git'], { env, stdio: 'inherit' })
execFileSync('gh', ['pr', 'list', '--repo', 'octo-org/website'], { env, stdio: 'inherit' })
```

</TabItem>
<TabItem value="py" label="Python">

```python
import os, subprocess

token = connections.get_token(connection=connection["id"], scope=[scope])
env = {**os.environ, **kyaos.connections.git_env(token)}
subprocess.run(["git", "clone", "https://github.com/octo-org/website.git"], env=env, check=True)
subprocess.run(["gh", "pr", "list", "--repo", "octo-org/website"], env=env, check=True)
```

</TabItem>
</Tabs>

### Open a pull request

A token does only what its scopes allow. `gh pr create` needs `pulls:write` for the repository, and pushing the branch first needs `repo:write`. Ask for both in `connect`, and name both in the token request, so one token does both (each repository named asks for the same pair). A token with `repo:write` alone pushes, but GitHub refuses the pull request with "Resource not accessible by integration".

The agent's owner ticks **Read and write** and **Pull requests** on the agent's GitHub connector for this.

<Tabs groupId="sdk-language">
<TabItem value="ts" label="TypeScript">

```typescript
const scope = [
  kyaos.connections.repoScope('write', 'acme/api'),
  kyaos.connections.githubScope('pulls', 'write', 'acme/api'),
]
const { accessToken } = await connections.getToken({ connection: connection.id }, { scope })
const env = { ...process.env, ...kyaos.connections.gitEnv(accessToken) }
execFileSync('git', ['push', 'origin', 'fix-typo'], { cwd: 'api', env, stdio: 'inherit' })
execFileSync('gh', ['pr', 'create', '--repo', 'acme/api', '--head', 'fix-typo', '--fill'], { cwd: 'api', env, stdio: 'inherit' })
```

</TabItem>
<TabItem value="py" label="Python">

```python
from helix_sdk.connections import github_scope, repo_scope

scopes = [repo_scope("write", "acme/api"), github_scope("pulls", "write", "acme/api")]
token = connections.get_token(connection=connection["id"], scope=scopes)
env = {**os.environ, **kyaos.connections.git_env(token)}
subprocess.run(["git", "push", "origin", "fix-typo"], env=env, check=True)
subprocess.run(["gh", "pr", "create", "--repo", "acme/api", "--head", "fix-typo", "--fill"], env=env, check=True)
```

</TabItem>
</Tabs>

## The connections client

Every call to Helix is a request the agent signs with its own DID key, and the token request is an RFC 8693 token exchange (`POST /v1/token`). The JavaScript client is `kyaos.connections.createConnectionsClient({ helixUrl, signer })`; the Python one is `kyaos.connections.create_connections_client(helix_url, signer)`, synchronous, with keyword arguments.

| JavaScript | Python | What it does |
| --- | --- | --- |
| `connect({ connector, scopes, appUserId, label?, returnUrl? })` | `connect(connector, scopes, app_user_id=, label=, return_url=)` | Starts a connection. Returns the [outcome](#asking-again-what-connect-answers): `{ outcome, connection, authorizationUrl?, expiresAt?, missingScopes?, replaces? }` (Python adds `missing_scopes`). |
| `status(connectionId)` | `status(connection_id)` | The connection: `pending`, `authorizing`, `active`, `denied`, `expired` or `revoked`. |
| `list(appUserId, { connector? })` | `list(app_user_id, connector=)` | The person's live connections held by this agent, newest first. |
| `waitUntilActive(result \| id, { timeoutMs?, intervalMs? })` | `wait_until_active(result \| id, timeout_seconds=, interval_seconds=)` | Waits until the user finished, up to 10 minutes by default. At once for `already_connected`. |
| `getToken(target, { scope, resource?, grant? })` | `get_token(connection= \| connector= + app_user_id=, scope=, resource=, grant=)` | A token for one use. `scope` is required: without it, `scope_required` and nothing is sent. By connector and `appUserId`, HelixID uses the newest connection whose service visa covers `scope`. |
| `revoke(connectionId)` | `revoke(connection_id)` | Revokes one connection. |
| `disconnect(target)` | `disconnect(connection= \| connector= + app_user_id=, label=)` | Revokes one connection by id, or every active one at a connector for that person. |

With `{ connection }` and no `resource`, HelixID uses the connection's connector's own. In Python the token is an `UpstreamToken` whose `repr` leaves the token out, so logging it leaks nothing.

### Chat tools

`kyaos.connections.tools(client, { appUserId })` (`tools(client, app_user_id)` in Python) gives the agent's model three tools, in this order: `list_connections`, `disconnect_connection` and `request_connection`. With them a user can say "connect my GitHub for acme/api" or "disconnect my GitHub" without the developer writing that path. They never throw for something HelixID refused: they return `{ ok: false, error, message, fixUrl? }`.

- **`list_connections`** — input `{connector?}`. Returns `{ok: true, connections: [{connector, label, account, status, scopes}]}`.
- **`disconnect_connection`** — input `{connector?, label?}`, both optional.
  - With no `connector`, it looks at the person's active connections. With exactly one connected account (one connector and label; a read and a later write service visa there count as one), it disconnects it. With several, it returns `{ok: false, error: 'connector_required', connections: [...]}` so the model can ask which one. With none, it returns `{ok: false, error: 'connection_not_found'}`.
  - On success it returns `{ok: true, disconnected: [...], upstreamRevoked}`. HelixID revokes the service visas and the upstream tokens.

- **`request_connection`** — input `{repository, access, extras?}`: `repository` as `owner/repo`, `access` `read` (clone and fetch) or `write` (also push), both required. `extras` asks for more in the same repository:

  | Extra | Scope |
  | --- | --- |
  | `pulls` | `pulls:write` |
  | `issues:read` | `issues:read` |
  | `issues:write` | `issues:write` |
  | `checks` | `checks:read` |
  | `workflows` | `workflows:write`, only with `access: 'write'` |

  An unknown extra, both issues levels, or `workflows` with `access: 'read'` is refused before anything is sent, with `{ok: false, error: 'invalid_request', message}`. It calls `connect` for GitHub with the tools' `appUserId`. It never returns a token.
  - `{ok: true, status: 'link', authorizationUrl, expiresAt, connectionId}` (a new or reused link): the model shows `authorizationUrl` to the user, asks them to open it, approve on Helix and sign in at GitHub, and waits until they say they are done before using the repository. The link stops working at `expiresAt`.
  - When the link [replaces](#asking-for-more-than-the-connection-covers) the user's connection, the answer also has `missingScopes` and a `message`, for example: "The current connection does not cover: open and update pull requests in acme/api. Show the user this link to approve; the old connection is replaced when they do."
  - `{ok: true, status: 'already_connected', connectionId}`: the user already connected it. The model carries on; there is nothing for the user to do.
  - The tool's description tells the model this, to ask for write only when it needs to push, and when to ask for each extra: `pulls` to open a pull request, `issues:read` or `issues:write` for issues, `checks` for CI results, and `workflows` (with write) to change workflow files.

## From the command line

`helix connect` checks a connection end to end with no code. It is in [`@helixid/cli`](../sdk/cli.md#connections) and in the Python SDK's `helix` command, with the same options and output:

```bash
export HELIX_AGENT_DID=did:web:...   # the agent, from the console
export HELIX_API_KEY=...             # the agent's API key, from the console
helix connect github --repo acme/api --access read --app-user-id u_42
```

It prints the link or "already connected", waits for the user, gets a token and makes one harmless GitHub call, then prints success or Helix's refusal with its fix link. It never prints the token. `helix connections list` and `helix connections disconnect` do the rest.

`--with` asks for more than the code in the same repository, comma-separated: `pulls`, `issues` (read and write), `issues:read`, `checks` and `workflows`. `workflows` without `--access write` is refused before anything is sent. When the person's connection doesn't cover everything asked, it prints "Your current connection does not cover: …; approve the new link (it replaces the old connection)". See [`helix connect`](../sdk/cli.md#connections).

```bash
helix connect github --repo acme/api --access write --with pulls,checks --app-user-id u_42
```

## In the console

The account that owns an agent manages its connectors and its users' linked accounts in the hosted console.

### The Connections page

The **Connections** page has two tabs:

- **Connectors** (the default): pick an agent and manage its connectors, as on the agent's page.
- **Linked accounts**: every connection of the account's agents — the agent, the person, the linked account, the scopes, the status and when it was last used — with **Revoke** on each. It can be filtered to one agent. Each row names the connector by its display name, such as "GitHub".

### The agent's page

Each agent has its own page (from **Agent page** on its passport, the registry's My agents, or the Connections page). It has:

- **Connectors**, the main part. Every connector the operator turned on is listed, with **Add to this agent**.
  - GitHub asks for a level for the code: **Read only** or **Read and write**. Under **Also allow** the owner can tick more, each with its own [base visas](#the-agents-base-visas):
    - **Pull requests**: open and update pull requests.
    - **Issues**: read issues, with a **Write** box to also open, edit and comment on them.
    - **CI results**: see checks and commit statuses.
    - **Workflow files**: change `.github/workflows` files. Only with **Read and write**; unticking Write unticks it.

    The card then says the level and what else is allowed, for example "Read and write · Pull requests · CI results". Another connector asks which of its scopes to tick.
  - **Change access** (or **Change scopes**) changes it. Unticking an option revokes its base visas, and at once the live tokens already handed out that carry that permission; the connections stay. Ticking it again needs no new approval from the user. Lowering to read only while **Workflow files** is ticked turns Workflow files off too (the API refuses read only with Workflow files: "Workflow files need Write"). Lowering read and write to read only revokes the write base visa, and at once the write tokens already handed out. The connections stay: token requests that name a read scope keep working, and write requests are refused with `capability_missing`. If a hand-typed `github:repo:write` base visa remains, the agent can still push: its write tokens are not revoked, and the console says so. The console says what happened, for example "Changed GitHub to Read only. 1 base visa revoked; existing connections stay. 2 write tokens already handed out were revoked." Raising back to read and write needs no new approval from the user.
  - When the agent also holds a hand-typed base visa beside an added connector, the connector shows a note, for example "This agent also has `github:repo:write` as a manual base visa, so it can still push.", with **Remove manual base visa**.
  - **Remove** revokes the connector's base visas and ends the agent's connections for it at once. Its users must connect again. If a connection could not be ended, the console says "GitHub is not fully removed: …", with how many connections could not be ended, and "Remove GitHub again to finish". The connector stays listed as incomplete until you do.
  - One change at a time: while another change to the same connector on the same agent is running, a second one waits, and after 15 seconds is refused (`409 CONNECTOR_CHANGE_IN_PROGRESS`). The console says "Another change to this connector is in progress; try again in a moment."
  - When Helix cannot issue a base visa the connector needs (`409 BASE_VISA_NOT_ISSUED`), nothing is changed, and the console says "Helix could not issue the base visa this connector needs, so nothing was changed. Try again in a moment.", followed by Helix's reason.
  - For an agent that is not active yet, an added connector shows "Added: Read and write — base visas are issued when the agent becomes active", with no base visas listed. **Change access** and **Remove** still work.
  - When the agent already holds a matching scope typed by hand, the connector shows as **Available (manual scope)**. **Add** turns it into a connector-managed one, without issuing a second base visa.
  - A connector the operator has turned off since can only be removed. A revoked agent gets no **Add** or **Change**.
- **What it holds**: the agent's base visas and service visas. A base visa a connector added is marked "added by the GitHub connector" (also on the passport). It has no **Remove** button; **Change in Connectors** jumps to that connector and highlights it.
- **Allowed return URLs**: the list `returnUrl` must match, up to 20.
- **Linked accounts**: this agent's, with **Revoke**, in a side column, with a link to the filtered **Linked accounts** tab.

**Incomplete and Repair.** A connector whose base visa was revoked some other way shows as "Incomplete: missing `github:repo:write`" (or whatever is missing, `github:pulls:write` say), with **Repair**. Repair issues what is missing again.

Revoking a connector-managed scope by hand is refused with `409 CONNECTOR_MANAGED`, with a link to the connector. Change its access or remove the connector instead.

### Agent onboarding

When you onboard an agent, **Advanced settings** has **Add connectors to this agent**, with the same choices. The connectors you choose are added to every new agent, at once. The scope box stays free text, and may stay empty once a connector is chosen.

- An agent that is active at once gets its base visas straight away: "Added GitHub: Read and write."
- An agent that holds its own key and is still waiting for `helix init` or its own hosting gets them when it becomes active: "Added GitHub: Read and write. Its base visas are issued when the agent becomes active."

Until then the connector is recorded as added (`pendingActivation`) and nothing is issued. When the agent becomes active, through `helix init` or once its own-hosted documents resolve, Helix issues their base visas, marked as added by the connector. If that fails, activation still goes ahead, and the connector shows as incomplete until **Repair**. An own-hosted agent's card is made at enrollment, so these base visas show on the card it published only after the owner publishes it again.

### Fix links

Wherever the console shows a refusal that carries a fix link, a **Fix this** link follows the message. A fix link opened while signed out leads to the same page after sign-in.

## Ending a connection

A connection ends when:

- the agent disconnects it (`revoke`, `disconnect`, the `disconnect_connection` tool, or `helix connections disconnect`);
- the account that owns the agent revokes it under **Linked accounts**;
- the service visa behind it is revoked, for example on the console;
- **the owner removes the connector from the agent.** Its connections there end at once, with reason `connector_removed`;
- **the agent is revoked.** Revoking an agent (`POST /v1/agents/:did/revoke`) ends every connection it holds at once — the service visas, the upstream tokens HelixID keeps and any live GitHub installation tokens — not at its next token request. Each is audited as `delegation.revoked` with reason `agent_revoked`. See [Revoking an agent](./revocation.md#revoking-an-agent).

Each ending revokes the service visa, revokes the user's token at the upstream where the connector supports it, and for GitHub revokes every live installation token at GitHub.

The account routes behind the console are listed in [HTTP API](../sdk/http-api.md#connections-and-agent-connectors).
