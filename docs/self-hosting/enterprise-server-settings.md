---
id: enterprise-server-settings
title: Enterprise Server Settings
sidebar_label: Enterprise server settings
sidebar_position: 3
description: Settings of the hosted service's server, and of an enterprise install of it — the console link used for fix links, and the connection expiry sweep.
---

# Enterprise server settings

The hosted service's server reads these, and so does an enterprise install of it run on your own infrastructure. The open-source `helixid` server has no accounts and no connections, and does not read them: its settings are in [Environment & Configuration](./configuration.md).

## Console link

| Variable | Default | Notes |
| --- | --- | --- |
| `HOSTED_CONSOLE_BASE_URL` | `https://app.helixid.dev` | Where the console is served. Used to build email-verification links, and the fix links that refusals carry (`error.fixUrl`, or `error_uri` from the token endpoint): the agent's page, its Connectors section, Linked accounts and the verify page. An install with its own console sets its own, so its fix links point there. See [Fix links in refusals](../sdk/http-api.md#fix-links-in-refusals). |

## Connections

| Variable | Default | Bounds | Notes |
| --- | --- | --- | --- |
| `CONNECTION_EXPIRY_SWEEP_ENABLED` | `true` | `true`, `false` (also `1`/`0`, `yes`/`no`, `on`/`off`) | Runs the background sweep that expires connection links nobody finished: the consent page, the sign-in, or the GitHub App install step. Without it, such a link expires only when it is next read. |
| `CONNECTION_EXPIRY_SWEEP_INTERVAL_SECONDS` | `60` | 1–86400 | How often the sweep runs. |
| `CONNECTION_GRANT_TTL_SECONDS` | `31536000` (365 days) | | How long the service visa behind a connection lasts. |

A connection link expires 10 minutes after it was made. When the sweep (or the next read) expires one, any GitHub token it picked up is revoked at GitHub and deleted. The sweep is safe with several API instances. A malformed sweep value stops the server at startup.

Connector secrets and users' tokens are sealed under a key derived from `HOSTED_KEY_ENCRYPTION_KEY`, so set that too, or they won't survive a restart.

There is no GitHub OAuth App setting. GitHub is connected through Helix's GitHub App, which a Helix operator adds as a connector on the console's **Operator** page. See [Connections](../concepts/connections.md).

The GitHub App needs the permissions Contents (read and write), Metadata (read), Pull requests (read and write), Issues (read and write), Checks (read), Commit statuses (read) and Workflows (read and write), set on the App's settings page at GitHub. After the App gains one, each account or organization that installed it must accept it on GitHub; until then a token that needs it is refused with `upstream_permission_missing`. See [The GitHub App's permissions](../concepts/connections.md#the-github-apps-permissions).
