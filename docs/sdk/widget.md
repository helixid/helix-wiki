---
id: widget
title: "@helixid/widget"
sidebar_label: "@helixid/widget"
sidebar_position: 7
description: The earlier consent widget, and where consent happens now.
---

# `@helixid/widget`

:::caution[Superseded]
`@helixid/widget` was built for the earlier consent model, in which a service issued a grant credential itself after showing its own consent page. That model is gone. The routes this package's server half called (`/v1/service-delegation-grants` and its `agent-scopes`) no longer exist, so `resolveConsentScopes()` cannot work against a current HelixID API.
:::

## Where consent happens now

Consent is part of the call flow. A service does not build a scope-resolution route or issue a grant itself.

1. An agent with a DID but no grant calls a tool that needs the user's consent. It sends a signed request proof.
2. The service's gate answers `needs_authorization`, with a consent link and a resume token.
3. The user opens the link and approves.
4. The agent retries with the resume token, and carries the grant on later calls.

On the service side this is the `needsAuthorization` option of the gate, and `requireDelegation` on the tools that need consent. See [MCP Integration](../integrations/mcp.md#agents-that-are-not-yet-authorized) and [Who Issues What](../concepts/two-issuer-model.md#the-consent-flow).

## What is still in the package

The browser entry point, `@helixid/widget`, has a headless consent-selection controller (`createConsentController()`): scope checkboxes, a durability choice, and `onAccept` / `onDecline`. It holds no credential logic and makes no HelixID call of its own. Nothing in the current consent flow needs it.
