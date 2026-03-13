# pi-permission-gate

Permission gate extension for [Pi](https://github.com/badlogic/pi-mono) coding agent. Intercepts tool calls and bash commands with configurable rules, three-choice approval dialogs, and session-level decision caching.

## Features

- **Three-choice dialogs** — Yes / Yes, for this session / No (like Claude Code)
- **Session cache** — "Yes, for session" remembers your decision until pi restarts
- **`cwd` permission** — allow tools freely inside working directory, ask outside
- **Bash wildcard patterns** — `git status` → allow, `git *` → ask, `sudo *` → deny
- **Destructive command detection** — `rm`, `uninstall`, `delete`, `purge`, `kill`, etc. always trigger at least "ask"
- **Simple config** — one JSONC file, auto-created with sensible defaults

## Install

```bash
pi install git:github.com/sam0sva1/pi-permission-gate
```

## How It Works

On every tool call, the extension checks permissions in this order:

### Bash commands

1. **Session cache** — if you already approved/denied this exact command, reuse that decision
2. **Destructive detection** — built-in patterns catch `rm`, `uninstall`, `delete`, `sudo`, `kill`, etc. and force at least "ask"
3. **Config patterns** — match against `bash` section rules (most specific pattern wins)
4. **Fallback** — `tools.bash` default (default: "ask")

### Tools with paths (read, grep, find, ls, write, edit)

1. If permission is `"cwd"` — resolve path, allow if inside working directory, ask if outside
2. If `"allow"` / `"deny"` / `"ask"` — apply directly

### Other tools (mcp, custom)

1. Check `tools.<name>` in config, fallback to "ask"

## Permission States

| State | Behavior |
|-------|----------|
| `"allow"` | Permit silently |
| `"ask"` | Three-choice dialog (Yes / Yes, for session / No) |
| `"deny"` | Block without asking |
| `"cwd"` | Allow inside working directory, ask outside |

## Config

Auto-created at `~/.pi/agent/permission-gate.jsonc` on first run.

```jsonc
{
  // Tool permissions
  "tools": {
    "read": "cwd",      // free inside project, ask outside
    "grep": "cwd",
    "find": "cwd",
    "ls": "cwd",
    "write": "ask",     // always ask
    "edit": "ask",
    "bash": "ask",      // default for bash (overridden by patterns)
    "mcp": "ask"
  },

  // Bash patterns (* = any substring, most specific wins)
  "bash": {
    "git status": "allow",
    "git diff *": "allow",
    "git log *": "allow",
    "ls *": "allow",
    "cat *": "allow",
    "echo *": "allow",
    "pwd": "allow",
    "grep *": "allow",
    "find *": "allow",
    // ...more read-only commands...

    "git *": "ask",
    "npm *": "ask",
    "docker *": "ask",
    // ...more interactive commands...

    "sudo *": "deny"
  }
}
```

### Bash Pattern Matching

- `*` matches any substring
- More specific pattern wins (by character count excluding `*`)
- On equal specificity, last in list wins
- Example: `git status` (specificity 10) beats `git *` (specificity 3)

### Built-in Destructive Patterns

These always trigger at least "ask", even if config says "allow":

| Pattern | Catches |
|---------|---------|
| `rm`, `rmdir` | File/directory removal |
| `uninstall`, `remove`, `delete` | Destructive operations |
| `purge`, `drop`, `destroy` | Cleanup/destruction |
| `sudo` | Privilege escalation |
| `chmod/chown 777` | Unsafe permissions |
| `mkfs`, `dd if=` | Low-level system ops |
| `kill`, `killall`, `pkill` | Process termination |
| `truncate` | File truncation |

## Session Cache

When you choose "Yes, for this session", the decision is cached in memory:

- **Bash**: keyed by normalized command (`bash:npm install`)
- **Tools**: keyed by tool name (`tool:write`)
- **CWD escapes**: keyed by tool + path (`cwd-escape:read:/etc/hosts`)

Cache resets on new session start. "No" is **not** cached — you get asked again next time (in case you change your mind).

## Non-interactive Mode

In print mode (`pi -p`) where there's no UI, all "ask" permissions are automatically blocked. Only "allow" rules pass through.

## License

MIT
