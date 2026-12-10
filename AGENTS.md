# opencode-plugin-peers (fork)

Fork of `jkrandom-sudo/opencode-plugin-peers`. It is an OpenCode plugin for
cross-session messaging. Independent OpenCode sessions on the same machine
discover each other and exchange plain-text messages. It is modeled after
Claude Code's cross-session messaging.

- Upstream: <https://github.com/jkrandom-sudo/opencode-plugin-peers>
- Fork: <https://github.com/chirag127/opencode-plugin-peers>
- Language: TypeScript (strict), ESM, Node >= 18, OpenCode >= 1.18.0.
- Knowledge notes: `okf/index.md`.

## Commands

| Job | Command |
| --- | --- |
| Install | `npm install` |
| Build | `npm run build` (`tsc -p tsconfig.json` to `dist/`) |
| Typecheck (lint) | `npm run typecheck` (`tsc --noEmit`) |
| Test | `npm test` (build, then `node --test tests/*.test.mjs`) |
| Focused test | `node --test tests/format.test.mjs` (after a build) |
| Publish check | `npm run dry-run` |

There is no separate linter. `npm run typecheck` is the lint step.

Healthy typecheck output:

```text
> opencode-plugin-peers@0.2.5 typecheck
> tsc --noEmit -p tsconfig.json
```

The command exits 0 and prints no errors.

Healthy focused test output:

```text
ℹ tests 21
ℹ pass 21
ℹ fail 0
```

The full `npm test` run includes `tests/real-opencode.test.mjs`, which starts
real OpenCode processes. On this machine the full suite did not finish within
300 seconds (checked 2026-12-10). Run focused test files for quick checks.

## Layout

- `src/index.ts`: V1 plugin entry (`server` hooks) and shared wiring.
- `src/v2.ts`: OpenCode 2.x entry (`Plugin.define({ id, setup })`).
- `src/tui.ts`: TUI entry for single-Enter slash commands.
- `src/registry.ts`, `src/listener.ts`, `src/transport.ts`, `src/sender.ts`:
  discovery and transport.
- `src/queue.ts`, `src/delivery.ts`, `src/outbox.ts`, `src/session-runtime.ts`:
  durable spool, delivery and ACKs.
- `src/gating.ts`, `src/permissions.ts`: inbound policy and peer permissions.
- `src/tools/peers-tools.ts`: `list_agents`, `send_message` and status tools.
- `commands/*.md`: slash command definitions shipped in the package.
- `tests/*.test.mjs`: Node test runner tests against `dist/`.
- `.github/workflows/plugin-scanner.yml`: HOL plugin security scan on push and PR.

## Constraints

- This is a fork. Work on the default branch `main` only. Upstream PRs use a
  short-lived branch cut from upstream `main`.
- Do not auto-format or lint-fix this repo. Keep diffs to the intended change.
- Keep `AGENTS.md` and `okf/` fork-only. Do not send them in upstream PRs.
- Tests import from `dist/`, so build before running a test file directly.
- Messages are plain text only. Keep the `peerPermissions` default at `ask`.
- The repo is public. Keep private paths, hosts and emails out of commits.
