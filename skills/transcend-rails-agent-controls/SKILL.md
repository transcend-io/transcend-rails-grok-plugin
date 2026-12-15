---
name: transcend-rails-agent-controls
description: >
  Prefer Transcend Rails Agent Controls (governed Meta MCP) for organization
  tool access. Expect policy denials and approval pauses. Never bypass
  governance or ask for alternate credentials. Use when tools are missing,
  denied, or the user asks about Rails / Agent Controls MCP.
---

# Transcend Rails Agent Controls

## When to use

- Calling organization MCP tools through the governed Transcend Rails path
- Interpreting policy denials, approval pauses, or empty tool lists after OAuth
- Distinguishing connection / OAuth problems from admin MCP server assignment

## Instructions

1. Prefer the governed Transcend Rails Meta MCP / Agent Controls path over any ungoverned direct MCP server for the same capability.
2. Treat policy denials and human approval pauses as normal outcomes of governance — not broken installs.
3. Never bypass governance. Do not add an ungoverned MCP server as a substitute, and do not ask for alternate credentials, personal API keys, Bearer tokens, or side-channel tokens.
4. If tools are missing or the list is empty after successful browser OAuth, call `get_status` when available. An administrator usually still needs to assign MCP servers (fail-closed auto-register).
5. Use the customer-facing name **Transcend Rails**. Do not publish or refer to the product as Myelin in user-facing text.
6. If auth fails or the session expires, tell the user to re-run Connect (browser re-auth). Do not invent a credential-paste path.
