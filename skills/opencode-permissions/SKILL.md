---
name: opencode-permissions
version: 1.0.0
author: dercode
description: Provides specific guidance on configuring OpenCode permission controls, separate from the general opencode-config skill
long_description: This skill focuses exclusively on OpenCode permission configuration, covering permission types, available permissions, permission strategies (allow/deny/ask), configuration examples, best practices, and integration with custom agents and tool restrictions.
---

# OpenCode Permissions Configuration

This skill provides comprehensive guidance on configuring OpenCode permission controls. It focuses exclusively on permissions, rather than general OpenCode configuration.

## Quick Start

Before implementing permissions, follow the **anthropics/skill-creator approach**: configure your own environment first before executing the plan for checking permissions programmatically.

## Understanding Permission Strategies

OpenCode supports three main permission strategies:

### 1. Allow (`allow`)

Automatically grants permission for specific tools or operations. Best for trusted environments and frequently used operations.

**Example:**

```typescript
{
  "permissions": {
    "tool_use": {
      "edit.enabled": true,
      "write.enabled": true
    }
  }
}
```

### 2. Deny (`deny`)

Explicitly blocks permission for specific tools or operations. Used to prevent unauthorized access or dangerous operations.

**Example:**

```typescript
{
  "permissions": {
    "tool_use": {
      "write.enabled": false,
      "bash.enabled": false
    }
  }
}
```

### 3. Ask (`ask`)

Requires user approval before executing operations. Best for sensitive or high-risk operations. Opens an approval dialog to verify intention.

**Example:**

```typescript
{
  "permissions": {
    "tool_use": {
      "delete.enabled": "ask",
      "git_commit.enabled": "ask"
    }
  }
}
```

## Available Permissions by Tool

### General Tools

| Permission | Type | Strategy | Description |
|------------|------|----------|-------------|
| edit.enabled | boolean/string | allow, deny, ask | Controls ability to edit files |
| read.enabled | boolean/string | allow, deny, ask | Controls ability to read files |
| write.enabled | boolean/string | allow, deny, ask | Controls ability to write files |
| bash.enabled | boolean/string | allow, deny, ask | Controls ability to execute bash commands |
| glob.enabled | boolean/string | allow, deny, ask | Controls ability to search for files |
| grep.enabled | boolean/string | allow, deny, ask | Controls ability to search file contents |
| webfetch.enabled | boolean/string | allow, deny, ask | Controls ability to fetch web content |
| websearch.enabled | boolean/string | allow, deny, ask | Controls ability to search the web |
| task.enabled | boolean/string | allow, deny, ask | Controls ability to use the Task tool for subagents |
| skill.enabled | boolean/string | allow, deny, ask | Controls ability to use the Skill tool |

### Git-Specific Permissions

| Permission | Type | Strategy | Description |
|------------|------|----------|-------------|
| git_add.enabled | boolean/string | allow, deny, ask | Controls ability to stage files for commit |
| git_commit.enabled | boolean/string | allow, deny, ask | Controls ability to commit changes |
| git_push.enabled | boolean/string | allow, deny, ask | Controls ability to push commits to remote |
| git_pull.enabled | boolean/string | allow, deny, ask | Controls ability to pull changes from remote |
| git_status.enabled | boolean/string | allow, deny, ask | Controls ability to check repository status |

### OpenCode-Specific Permissions

| Permission | Type | Strategy | Description |
|------------|------|----------|-------------|
| opencode_skills_install.enabled | boolean/string | allow, deny, ask | Controls ability to install new skills |
| opencode_skills_update.enabled | boolean/string | allow, deny, ask | Controls ability to update installed skills |
| opencode_skills_uninstall.enabled | boolean/string | allow, deny, ask | Controls ability to uninstall skills |

## Which Permissions Require Ask?

Use `ask` for permissions that involve:

- **Sensitive Data Operations**: Reading or writing configuration files, secrets, environment variables
- **System Changes**: Deleting files, executing destructive commands, modifying system settings
- **External Network Access**: Web requests, API calls, pushing/pulling to remotes
- **State Alterations**: Committing changes, deploying code, modifying agent configurations
- **Tool Usage with Side Effects**: Bash commands, file modifications, skill installations

### High-Confidence Ask Permissions

```typescript
{
  "permissions": {
    "write.enabled": "ask",
    "bash.enabled": "ask",
    "git_commit.enabled": "ask",
    "opencode_skills_install.enabled": "ask"
  }
}
```

### Safe Permissions

Use `allow` for permissions involving:

- Information gathering: `read`, `grep`, `glob`, `webfetch`, `git_status`
- Non-destructive operations: `git_add` (staging only), `task` (checking status)
- Safe exploration activities

```typescript
{
  "permissions": {
    "read.enabled": true,
    "grep.enabled": true,
    "glob.enabled": true,
    "task.enabled": true
  }
}
```

## Configuration Examples

### Full Permission Set with Mixed Strategies

```typescript
{
  "permissions": {
    "tool_use": {
      "read.enabled": true,
      "edit.enabled": "ask",
      "write.enabled": "ask",
      "bash.enabled": "ask",
      "glob.enabled": true,
      "grep.enabled": true,
      "webfetch.enabled": "ask",
      "websearch.enabled": "ask",
      "task.enabled": true,
      "skill.enabled": "ask"
    },
    "git": {
      "status.enabled": true,
      "add.enabled": true,
      "commit.enabled": "ask",
      "push.enabled": "ask",
      "pull.enabled": "ask"
    },
    "opencode": {
      "skills_install.enabled": "ask",
      "skills_update.enabled": "ask",
      "skills_uninstall.enabled": "ask"
    }
  }
}
```

### Default Development Config

For a typical development environment with good security posture:

```typescript
{
  "permissions": {
    "tool_use": {
      "read.enabled": true,
      "edit.enabled": "ask",
      "write.enabled": "ask",
      "bash.enabled": "ask",
      "glob.enabled": true,
      "grep.enabled": true,
      "webfetch.enabled": "ask",
      "websearch.enabled": "ask",
      "task.enabled": true,
      "skill.enabled": "ask"
    },
    "git": {
      "status.enabled": true,
      "add.enabled": true,
      "commit.enabled": "ask",
      "push.enabled": "ask"
    }
  }
}
```

### Minimal Production Config

For high-security production environments:

```typescript
{
  "permissions": {
    "tool_use": {
      "read.enabled": true,
      "edit.enabled": "ask",
      "write.enabled": "ask",
      "bash.enabled": "ask",
      "glob.enabled": "ask",
      "grep.enabled": "ask"
    }
  }
}
```

## Permissions Priority and Config Sources

Permissions are evaluated in the following priority order:

1. **Hardcoded**: Permissions directly in the permission object
2. **Agent Configuration**: Configuration applied to the specific agent
3. **User Configuration**: Configuration specified by the user in CLI or UI
4. **Default**: Built-in defaults when all else is unspecified

### Configuration Interaction

Permissions from different sources interact as follows:

- **Agent-level**: Overrides both user and default permissions
- **User-level**: Overrides only default permissions (but doesn't override agent-level)
- **Hardcoded**: Base level that other sources build upon

### Checking Current Permissions

To programmatically check permissions during execution:

```typescript
// Check if a specific permission is allowed
const canEdit = checkPermission("tool_use.edit.enabled");

// Check current permission value
const permissionValue = getPermission("tool_use.write.enabled");

// Test a permission strategy
if (permissionValue === "ask") {
  await askApproval("This operation requires approval");
}
```

## Custom Agents and Tool Restrictions

### Agent-Level Permission Overrides

Custom agents can override permissions defined at the user level:

```typescript
{
  "agents": {
    "reviewer": {
      "description": "Code review agent with minimal permissions",
      "permissions": {
        "tool_use": {
          "read.enabled": true,
          "edit.enabled": false,
          "write.enabled": false,
          "bash.enabled": false
        }
      }
    },
    "deployer": {
      "description": "Deployment agent with elevated git permissions",
      "permissions": {
        "tool_use": {
          "edit.enabled": true,
          "write.enabled": true,
          "bash.enabled": "ask"
        },
        "git": {
          "push.enabled": true,
          "pull.enabled": true,
          "commit.enabled": "ask"
        }
      }
    }
  }
}
```

### Restricted Tool Use

You can restrict tool usage at the agent level beyond permission settings:

```typescript
{
  "agents": {
    "safe-executor": {
      "description": "Agent with strict tool restrictions",
      "permissions": {
        "tool_use": {
          "bash.enabled": "ask",
          "webfetch.enabled": false,
          "websearch.enabled": false
        }
      },
      "restricted_tools": [
        "bash"  // Agents cannot use this tool even if permissions allow
      ]
    }
  }
}
```

## Permission Examples by Use Case

### Example 1: Git Operations

**Scenario**: Review and stage code changes, but commit and push require approval.

```typescript
{
  "permissions": {
    "git": {
      "status.enabled": true,
      "add.enabled": true,
      "commit.enabled": "ask",
      "push.enabled": "ask",
      "pull.enabled": true
    }
  }
}
```

### Example 2: File Management

**Scenario**: Can read and search files, but modifications require approval.

```typescript
{
  "permissions": {
    "tool_use": {
      "read.enabled": true,
      "edit.enabled": "ask",
      "write.enabled": "ask",
      "glob.enabled": true,
      "grep.enabled": true
    }
  }
}
```

### Example 3: Network Operations

**Scenario**: Can fetch code, but external network requests require approval.

```typescript
{
  "permissions": {
    "tool_use": {
      "webfetch.enabled": "ask",
      "websearch.enabled": "ask",
      "bash.enabled": "ask"  // Using bash for network operations
    },
    "tool_restrictions": {
      "allow_network_operations": false
    }
  }
}
```

### Example 4: Skill Management

**Scenario**: Agents can check skills but require approval to install new ones.

```typescript
{
  "permissions": {
    "opencode": {
      "skills_install.enabled": "ask",
      "skills_update.enabled": "ask",
      "skills_uninstall.enabled": "ask"
    }
  }
}
```

## Tuning Experience

For permission-related tool use, you can configure the `tune_experience` field to adjust behavior:

```typescript
{
  "permissions": {
    "tool_use": {
      "bash.enabled": {
        "strategy": "ask",
        "tune_experience": {
          "dashboard": {
            "primaryIntent": "system_operations",
            "skillSustainability": "medium",
            "learning_curve": "slow"
          }
        }
      }
    }
  }
}
```

### Tune Experience Fields

| Field | Type | Description |
|-------|------|-------------|
| dashboard.primaryIntent | string | User's primary goal (e.g., "development", "maintenance") |
| dashboard.skillSustainability | string | Long-term skill utility ("low", "medium", "high") |
| dashboard.learningCurve | string | Time to mastery for this permission ("fast", "medium", "slow") |

### Best Practices for Tuning

1. **Practical Scenarios**: Start with concrete, realistic scenarios where permissions are needed
2. **Gradual Exposure**: Begin with broad permissions (`allow`) and narrow to specific `ask` cases
3. **User Feedback**: After testing, adjust permissions based on approval patterns
4. **Documentation**: Track which operations require approval to maintain consistency

## Security and Productivity Balance

### Common Patterns

| Situation | Recommended Strategy | Rationale |
|-----------|---------------------|-----------|
| **Local Development** | Moderate approvals | Balance convenience with basic safety |
| **Code Review** | Minimal approvals | Focus on reading/writing only |
| **Production Deploy** | High approvals | Prevent unintended deployments |
| **CI/CD Pipelines** | Strict, explicitly defined | Security first, with proper restrictions |
| **Collaborative Work** | Flexible approach | Trust team but approve destructive actions |
| **Learning Environment** | Low approvals | Prioritize exploration |

### Database Considerations

When using databases for permissions (like `total_exposure` or `threat_model` attributes):

1. Align permissions with database security categories
2. Document why specific permissions correspond to threat categories
3. Update permissions when threat modeling changes

### Reducing Noise

To reduce approval request spam:

1. **Group Related Directories**: Apply permissions by directory scope
2. **Time-Based Exceptions**: Allow some operations for limited time periods
3. **Approval History**: Track which operations are frequently approved
4. **Escalation**: Include a way for users to grant temporary elevated permissions

## Permission Interaction Tips

### Understanding Permission Inheritance

1. Permissions are inherited from parent levels when not explicitly set
2. More specific permissions override less specific ones (e.g., `git.commit` overrides `git` root)
3. Check both explicit and inherited values when evaluating permissions

### Common Pitfalls

1. **Over-Permissioning**: Granting `allow` to sensitive operations prematurely
2. **Under-Permissioning**: Restricting tools too much, leading to poor performance
3. **Inconsistency**: Using different strategies (allow/deny/ask) inconsistently across similar operations
4. **Documentation Neglect**: Failing to document why specific permissions exist

### Getting Started Checklist

- [ ] Document your current permission configuration
- [ ] Identify high-risk operations that should use `ask`
- [ ] Set baseline safe permissions with `allow`
- [ ] Test approval flows with unrealistic scenarios
- [ ] Review and adjust based on actual usage patterns

## Conclusion

Effective permission configuration requires balancing security needs with operational efficiency. Start with a sensible baseline, then refine permissions based on real-world usage patterns. Always document your decisions and be ready to adjust as your workflows evolve.

For more detailed documentation, refer to: https://opencode.ai/docs/es/permissions/