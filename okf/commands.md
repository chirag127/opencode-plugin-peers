---
type: Reference
description: Build, typecheck, test and CI commands for opencode-plugin-peers, with observed results.
tags: [commands, build, test, ci]
generated: { by: claude-code, at: 2026-12-10 }
stale_after: 2027-06-10
sources:
  - id: pkg
    resource: package.json
    title: package.json scripts
  - id: ci
    resource: .github/workflows/plugin-scanner.yml
    title: Plugin Security Scan workflow
---

# Commands

## Scripts

| Script | Runs |
| --- | --- |
| `npm run build` | `tsc -p tsconfig.json` to `dist/` |
| `npm run typecheck` | `tsc --noEmit -p tsconfig.json` |
| `npm test` | `npm run build && node --test tests/*.test.mjs` |
| `npm run dry-run` | `npm publish --dry-run` |

`prepare` and `prepublishOnly` run the build.[^pkg] There is no lint script.

## Observed results (2026-12-10, Windows)

- `npm run typecheck`: exit 0, no errors.
- `npm run build`: exit 0.
- `node --test tests/format.test.mjs tests/commands.test.mjs`: 21 pass, 0 fail.
- Full `npm test`: did not finish within 300 seconds. The suite includes
  `tests/real-opencode.test.mjs`, which starts real OpenCode processes.

## CI

- `Plugin Security Scan` runs on push and pull request. It uses the HOL
  `ai-plugin-scanner-action` with `min_score: 80` and
  `fail_on_severity: high`.[^ci] CI does not run the tests.

[^pkg]: package.json `scripts`.
[^ci]: .github/workflows/plugin-scanner.yml.
