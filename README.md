# YJAITools

Claude Code plugin collection for AnyStories team.

## Structure

```
.claude-plugin/plugin.json  # Plugin manifest
skills/                     # Custom skills (SKILL.md per skill)
commands/                   # Simple slash commands (.md files)
agents/                     # Subagent definitions
hooks/hooks.json            # Event hooks
.mcp.json                   # MCP server configs
scripts/                    # Supporting scripts
```

## Usage

```bash
claude --plugin-dir /path/to/YJAITools
```

Or install via Claude Code:
```bash
claude /plugin install /path/to/YJAITools
```
