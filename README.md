# pi-permission-gate

Workspace-first, ask-based permission gate for [Pi](https://github.com/badlogic/pi-mono).

Intercepts tool calls before they execute and applies a workspace-derived policy:

- trusted root defaults to the current `cwd`
- read-only tools inside trusted roots are auto-allowed
- access outside trusted roots is **ask**, not deny
- mutation tools (`edit` / `write`) are approved per file
- browse tools (`ls` / `find` / `grep`) get subtree-scoped session grants
- sensitive paths always ask once and are never cached
- meta-tools always ask once and are never cached
- risky bash commands ask once; safe commands use a narrow allowlist
- all decisions are audit-logged into the session JSONL

## Install

```bash
pi install git:github.com/sam0sva1/pi-permission-gate
```

Or try without installing:

```bash
pi -e git:github.com/sam0sva1/pi-permission-gate
```

## Config

Auto-created at `~/.pi/agent/permission-gate.jsonc` on first run.

See [`examples/permission-gate.example.jsonc`](examples/permission-gate.example.jsonc) for a commented example.

Config fields:

| Field | Purpose |
|---|---|
| `trustedRoots` | Directories where read-only tools are auto-allowed (default: `["."]`) |
| `sensitivePaths` | Paths that always ask once, even inside trusted roots |
| `alwaysAskTools` | Meta-tools that always ask once and are never cached |
| `tools` | Fallback permissions for custom/other tools |
| `bash` | Bash command patterns with `allow` / `ask` rules |

Legacy values like `"deny"` and `"cwd"` are automatically migrated to the new ask-based model with user-visible notices.

## Commands

- `/permissions` — show active session grants
- `/permissions clear` — clear all active grants

## How It Works

### Policy model

| Scenario | Action |
|---|---|
| `read` / `ls` / `find` / `grep` inside trusted root | auto-allow |
| `read` outside trusted root | ask-session (exact path grant) |
| `ls` / `find` / `grep` outside trusted root | ask-session (subtree directory grant) |
| `edit` / `write` anywhere | ask-session (per-file grant) |
| sensitive path (`.env`, `.git/`, etc.) | ask-once, never cached |
| meta-tool (`mcp`, `subagent`, etc.) | ask-once, never cached |
| safe bash (`pwd`, `git status`, etc.) | auto-allow |
| non-risky bash matching config `ask` rule | ask-session (exact command grant) |
| risky bash (pipes, package managers, etc.) | ask-once, never cached |
| no UI available (print mode) | blocked |

### Grant model

Active grants are **ephemeral** — they live only in memory and reset on session lifecycle changes.

- **Exact grants**: `read-path`, `modify-file`, `bash` — cover one specific target
- **Subtree grants**: `browse-path` — cover a directory and all its descendants

### Audit model

All decisions are persisted as custom entries in the session JSONL with `customType = "permission-gate"`.

Audit scopes: `policy`, `session-grant`, `once`, `session`, `ask-once`, `grant-clear`, `blocked-no-ui`.

## Architecture

The extension is split into a thin runtime adapter plus testable support modules:

| Module | Role |
|---|---|
| `permission-gate.ts` | Thin entrypoint: wires Pi events, appends audit, shows UI |
| `adapter-core.ts` | Runtime wiring: classifies calls, manages grants, emits audit |
| `core.ts` | Pure policy logic: paths, bash, tools, prompts, audit format |
| `runtime-state.ts` | Config loading, immutable snapshots, boundary resets |
| `grant-store.ts` | Ephemeral exact/subtree grant storage |
| `notice-store.ts` | Delivery-aware notice buffering |

See [`extensions/permission-gate/README.md`](extensions/permission-gate/README.md) for full architecture, invariants, operational notes, and behavior examples.

## Development

### Source mirror

The canonical development copy lives at `~/.pi/agent/extensions/permission-gate.ts` (with support modules in `~/.pi/agent/extensions/permission-gate/`). This repository is a packaging mirror. After making changes in the development copy, sync them here before publishing.

### Tests

```bash
node --import <path-to-pi>/node_modules/@mariozechner/jiti/lib/jiti-register.mjs \
  --test extensions/permission-gate/*.test.ts
```

## License

MIT
