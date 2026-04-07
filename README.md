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

### opencode-permissions

Comprehensive guide for configuring [OpenCode](https://opencode.ai) permission controls, focusing exclusively on security and access management.

**Use when:** Configuring tool permissions, setting up approval flows (`ask`), managing access to sensitive operations, defining restricted tool usage for custom agents, or balancing security with productivity.

**Covers:**
- Permission strategies: `allow`, `deny`, and `ask` with approval flow
- Complete permission reference by tool type (general, git, OpenCode-specific)
- Configuration examples and best practices for different environments
- Agent-level permission overrides and custom agent restrictions
- Tuning experience, threat modeling, and permission priority
- Security-productivity balance and common use case scenarios

**Install:**
```bash
claude skills install dariogcode/skills/opencode-permissions
```

Or copy `opencode-permissions/SKILL.md` into your project's `.claude/skills/` directory.

## License

Apache License 2.0
