# Agent Skills

A collection of skills for AI coding agents. Skills are packaged instructions and scripts that extend agent capabilities.

Skills follow the [Agent Skills](https://agentskills.io/specification) format.

## Available Skills

### opencode-config

Complete reference for configuring [OpenCode](https://opencode.ai) via `opencode.json` or `.opencode/` directories.

**Use when:** Setting up OpenCode in a project, configuring models and providers, defining custom agents, managing tool permissions, setting up formatters, integrating MCP servers, or understanding how config files merge and take precedence.

**Covers:**
- Config file locations & precedence (7 sources, lowest to highest)
- Models & provider options (including Amazon Bedrock)
- Custom agents with tool restrictions and system prompts
- Commands & reusable task templates
- Tool enable/disable and permission controls (`ask` approval flow)
- Code formatters with custom commands and file extensions
- MCP server integrations
- Plugins, instructions, and context management
- Variable substitution (`{env:VAR}`, `{file:path}`) for secrets
- TUI settings, themes, keyboard bindings, sharing, and auto-update

**Install:**
```bash
claude skills install dariogcode/skills/opencode-config
```

Or copy `opencode-config/SKILL.md` into your project's `.claude/skills/` directory.

## License

Apache License 2.0
