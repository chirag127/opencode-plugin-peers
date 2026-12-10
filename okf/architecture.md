---
type: Architecture
description: How opencode-plugin-peers discovers sessions and delivers plain-text messages between them.
tags: [opencode, plugin, messaging, architecture]
generated: { by: claude-code, at: 2026-12-10 }
sources:
  - id: readme
    resource: README.md
    title: opencode-plugin-peers README
  - id: entry
    resource: src/index.ts
    title: V1 plugin entry
  - id: v2
    resource: src/v2.ts
    title: V2 plugin entry
---

# Architecture

## Entries

- One default export serves OpenCode 1.x (`server` hooks) and 2.x (`setup`).[^readme]
- `src/index.ts` wires the registry, listener, spool, delivery, outbox,
  sender, gating and commands.[^entry]
- `src/v2.ts` gives that machinery a V1-shaped client backed by the V2
  context. It maps tools, commands, events, prompts and permission replies
  to the V2 domains.[^v2]
- `src/tui.ts` adds a TUI entry so plugin slash commands run on the first
  Enter. It is loaded from `~/.config/opencode/tui.json`.[^readme]

## Message flow

- Discovery: each live session publishes a `0600` registry record (protocol
  v2), plus one v1 compatibility record for the most recent root session.[^readme]
- Transport: authenticated Unix-domain socket on macOS and Linux, loopback
  TCP on Windows, and a loopback HTTP listener for v1 senders.[^readme]
- Spool: each message is a `0600` JSON record under
  `spool/<endpoint>/{queued,held,inflight,done}` with atomic moves and locks.[^readme]
- Delivery: accepted messages are injected with one `promptAsync` call per
  message, also while the target is busy.[^readme]
- ACKs: HTTP acceptance is only a receipt. Final `delivered`, `refused`,
  `expired`, `dropped` or `duplicate` ACKs go to `outbox/<sender-endpoint>`.[^readme]
- Loop guard: chains longer than 4 hops are rejected.[^readme]

## Policy

- `inboundPolicy`: `accept` (default), `auto`, `hold` or `refuse`.[^readme]
- `peerPermissions`: `ask` (default), `allow` or `deny`. The protected-path
  guardrail in `allow` mode is best effort, not a boundary.[^readme]
- Storage default: `$XDG_DATA_HOME/opencode-plugin-peers`.[^readme]

[^readme]: README.md, "How it works", "Configuration" and "Security model".
[^entry]: src/index.ts header comment and imports.
[^v2]: src/v2.ts header comment.
