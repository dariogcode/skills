---
name: opencode-config
description: "Complete reference and assistant for configuring OpenCode (the AI coding assistant at opencode.ai) via opencode.json or .opencode/ directories. Use this skill whenever the user asks about: setting up OpenCode, editing opencode.json, configuring models/providers/agents/tools/permissions/MCP servers/formatters/themes/commands in OpenCode, questions about where config files go, how config merging/precedence works, variable substitution in OpenCode config, or any other OpenCode configuration topic. Also trigger when the user has an opencode.json file open or in their project and asks for help with it. Even if the user just says 'how do I configure opencode' or 'I want to set up agents in opencode' — use this skill."
license: Apache License 2.0
metadata:
  author: dariogcode
  version: "1.0"
---

# OpenCode Configuration

OpenCode is configured via JSON/JSONC files. The key behavior to understand: **configs merge, they don't replace**. Settings from multiple sources are combined, with later sources overriding earlier ones for conflicting keys.

Always add schema validation to enable IDE autocompletion:
```json
{
  "$schema": "https://opencode.ai/config.json"
}
```

---

## Config File Locations & Precedence

From lowest to highest priority (higher overrides lower on conflicts):

| Priority | Location | Notes |
|----------|----------|-------|
| 1 (lowest) | Remote — `.well-known/opencode` | Org-level defaults |
| 2 | Global — `~/.config/opencode/opencode.json` | User-wide settings |
| 3 | `OPENCODE_CONFIG` env var | Custom file path |
| 4 | Project — `opencode.json` in project root | Per-project settings |
| 5 | `.opencode/` directory | agents/, commands/, modes/, plugins/, skills/, tools/, themes/ |
| 6 | `OPENCODE_CONFIG_DIR` env var | Custom directory |
| 7 (highest) | `OPENCODE_CONFIG_CONTENT` env var | Inline JSON content |

**Tip:** The `.opencode/` subdirectories use plural names (`agents/`, `commands/`, etc.) but also support legacy singular names for backward compatibility.

---

## Configuration Sections

### Models

Set the primary and secondary models for the session:

```json
{
  "model": "anthropic/claude-sonnet-4-5",
  "small_model": "anthropic/claude-haiku-4-5"
}
```

Provider-level options (apply to all providers unless overridden):
- `timeout`: request timeout in ms (default: `300000`; set `false` to disable)
- `setCacheKey`: ensure cache key is always configured

**Amazon Bedrock** requires additional options:
```json
{
  "provider": {
    "amazon-bedrock": {
      "options": {
        "region": "us-east-1",
        "profile": "my-aws-profile",
        "endpoint": "https://bedrock-runtime.us-east-1.vpce-xxxxx.amazonaws.com"
      }
    }
  }
}
```

---

### Provider Controls

Restrict which providers are available:
```json
{
  "disabled_providers": ["openai", "gemini"],
  "enabled_providers": ["anthropic", "openai"]
}
```

---

### Agents

Define specialized agents with their own models, system prompts, and tool restrictions:

```json
{
  "agent": {
    "code-reviewer": {
      "description": "Reviews code for best practices and security",
      "model": "anthropic/claude-sonnet-4-5",
      "prompt": "You are a code reviewer focused on security and maintainability...",
      "tools": {
        "write": false,
        "edit": false
      }
    }
  },
  "default_agent": "plan"
}
```

- Each agent supports: `description`, `model`, `prompt`, `tools` (with per-tool booleans)
- `default_agent`: the agent used by default — must be a main agent, not a subagent
- Setting a tool to `false` in `tools` disables it for that agent

---

### Commands

Define reusable task templates that can be invoked:

```json
{
  "command": {
    "test": {
      "template": "Run the full test suite with coverage and report any failures",
      "description": "Run tests with coverage",
      "agent": "build",
      "model": "anthropic/claude-haiku-4-5"
    }
  }
}
```

---

### Tools

Disable specific tools globally (useful to restrict what OpenCode can do):

```json
{
  "tools": {
    "write": false,
    "bash": false
  }
}
```

---

### Permissions

Require explicit approval before running certain operations (default is allow-all):

```json
{
  "permission": {
    "edit": "ask",
    "bash": "ask"
  }
}
```

Set a tool permission to `"ask"` to require user confirmation before that tool runs.

---

### Formatters

Configure code formatters triggered after file edits. You can disable built-in formatters or define custom ones:

```json
{
  "formatter": {
    "prettier": {
      "disabled": true
    },
    "custom-prettier": {
      "command": ["npx", "prettier", "--write", "$FILE"],
      "environment": { "NODE_ENV": "development" },
      "extensions": [".js", ".ts", ".jsx", ".tsx"]
    }
  }
}
```

- `command`: array where `$FILE` is replaced with the file path
- `environment`: env vars injected when the formatter runs
- `extensions`: file extensions this formatter applies to

---

### MCP Servers

Configure Model Context Protocol integrations:

```json
{
  "mcp": {
    "my-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@my-org/mcp-server"]
    }
  }
}
```

---

### Plugins

Load plugins from npm or from `.opencode/plugins/` in your project:

```json
{
  "plugin": ["opencode-helicone-session", "@my-org/custom-plugin"]
}
```

---

### Instructions

Include documentation files as context for every session. Supports glob patterns:

```json
{
  "instructions": [
    "CONTRIBUTING.md",
    "docs/guidelines.md",
    ".cursor/rules/*.md"
  ]
}
```

Paths are relative to the config file directory, or absolute (starting with `/` or `~`).

---

### Sharing

Control session sharing behavior:

```json
{
  "share": "manual"
}
```

Options: `"manual"` (default — share only when you choose), `"auto"` (share automatically), `"disabled"` (disable sharing).

---

### Auto-Update

```json
{
  "autoupdate": true
}
```

Options: `true` (default — auto-install updates), `false` (no updates), `"notify"` (alert when updates are available but don't install).

---

### File Watcher

Exclude directories from the file watcher using glob patterns:

```json
{
  "watcher": {
    "ignore": ["node_modules/**", "dist/**", ".git/**"]
  }
}
```

---

### Context Compaction

Control how OpenCode manages context window limits:

```json
{
  "compaction": {
    "auto": true,
    "prune": true
  }
}
```

---

### TUI (Terminal UI) Settings

```json
{
  "tui": {
    "scroll_speed": 3,
    "scroll_acceleration": { "enabled": true },
    "diff_style": "auto"
  }
}
```

- `scroll_speed`: multiplier (default: `3`, minimum: `1`)
- `scroll_acceleration.enabled`: macOS-style acceleration; when enabled, overrides `scroll_speed`
- `diff_style`: `"auto"` (adapts to terminal width) or `"stacked"` (single column)

---

### Server

Configure the OpenCode server (used when running as a backend for a custom UI):

```json
{
  "server": {
    "port": 4096,
    "hostname": "0.0.0.0",
    "mdns": true,
    "mdnsDomain": "myproject.local",
    "cors": ["http://localhost:5173"]
  }
}
```

---

### Keyboard Bindings

Customize keyboard shortcuts:

```json
{
  "keybinds": {
    "submit": "ctrl+enter"
  }
}
```

---

### Theme

Set the visual theme for the TUI:

```json
{
  "theme": "opencode"
}
```

---

## Variable Substitution

You can reference environment variables and file contents anywhere in your config — useful for secrets.

**Environment variables:**
```json
{
  "model": "{env:OPENCODE_MODEL}",
  "provider": {
    "anthropic": {
      "options": {
        "apiKey": "{env:ANTHROPIC_API_KEY}"
      }
    }
  }
}
```

**File contents:**
```json
{
  "provider": {
    "openai": {
      "options": {
        "apiKey": "{file:~/.secrets/openai-key}"
      }
    }
  }
}
```

File paths can be:
- Relative to the config file's directory
- Absolute (starting with `/` or `~`)

---

## How to Help Users

When the user asks about a specific configuration topic:

1. **Identify the section** — which part of the config they need (models, agents, permissions, etc.)
2. **Show the relevant JSON snippet** with a complete, working example
3. **Explain the options** — what each field does, valid values, and defaults
4. **Address merging** if relevant — remind them that configs merge, so they only need to add/change the specific keys they want
5. **Point to the right file** — global (`~/.config/opencode/opencode.json`) for cross-project settings, project (`opencode.json`) for per-project settings

When creating or modifying an `opencode.json` file, always include the `$schema` line at the top.
