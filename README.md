# VibeTool AI Image Generator API: agent skill and MCP server

[AI Image Generator API](https://app.vibetool.org/ai-image-generator-api) is part of [VibeTool](https://app.vibetool.org). Text-to-image API with many styles, three ratios and saved characters.

This repository holds what an AI agent needs to use it with your own plan:

- **`skills/vibetool-image-api`**: an [Agent Skill](https://agentskills.io) (`SKILL.md` plus references): the order of steps, good prompts, limits and errors, and safe handling of your key.
- **`.mcp.json` / `server.json`**: the connection to the **MCP server** at `https://app.vibetool.org/mcp/image`.

You need an active plan and an API key: open https://app.vibetool.org/dashboard/ai-image-generator-api, tab **API keys & usage**, then **Generate API Key**. The key starts with `vt_` and is shown once.

## Install the skill

```bash
npx skills add https://app.vibetool.org --skill vibetool-image-api
```

or from this repository:

```bash
npx skills add Vibe-Tool-Org/vibetool-image-api-skill --skill vibetool-image-api
```

Or copy `skills/vibetool-image-api/` into your agent's skills folder (Claude Code: `~/.claude/skills/vibetool-image-api/`).

As a Claude Code plugin (skill and MCP server together):

```
/plugin marketplace add Vibe-Tool-Org/vibetool-image-api-skill
/plugin install vibetool-image-api@vibetool-image-api
```

Claude Code asks for your API key when you enable the plugin and keeps it as a secret setting.

## Connect the MCP server

Claude Code:

```bash
claude mcp add --transport http vibetool-image https://app.vibetool.org/mcp/image \
  --header "Authorization: Bearer $VIBETOOL_API_KEY"
```

Cursor, VS Code and Codex: https://app.vibetool.org/mcp

## What the agent can do

- Make images from text with any style and ratio
- Reuse saved characters and environments for a consistent look
- Find pictures made earlier
- Check whether the plan is active and the key's limits

Tools: `get_account_status`, `list_image_styles`, `generate_image`, `list_my_images`, `get_image`, `list_blueprints`

## What it can never do

It cannot delete anything, make or revoke keys, or change billing or your plan. The key's own limits (per minute, daily quota, allowed IPs and sites) and your plan apply to every call, the same as the REST API. A key made for one VibeTool product does not work on another product's server.

## Where the files are served from

The same skills are published by the site: `https://app.vibetool.org/.well-known/agent-skills/index.json`

## License

MIT. See `LICENSE`.

## Antigravity and Grok Build

This repository is also an Antigravity plugin (`plugin.json` and `mcp_config.json` at the root) and a Grok Build plugin (the `grok/` folder, which reads your key from an environment variable).

Clone it into `~/.gemini/config/plugins/` (or `.agents/plugins/` inside a workspace), or install it from a local folder with `agy plugin install ./folder`.

Antigravity asks for your own key when you enable the plugin and stores it locally.
