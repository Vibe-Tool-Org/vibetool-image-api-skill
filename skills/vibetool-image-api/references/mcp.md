# Image MCP server

Address: `https://app.vibetool.org/mcp/image`. Plain HTTP POST, JSON-RPC, no sessions. Listing tools and resources needs no key; calling a tool needs the customer's API key (`vt_...`) as `Authorization: Bearer` (or `X-Vibe-Api-Key`). A key from another VibeTool product is refused.

```bash
# Claude Code
claude mcp add --transport http vibetool-image https://app.vibetool.org/mcp/image --header "Authorization: Bearer $VIBETOOL_API_KEY"
```

Cursor (`~/.cursor/mcp.json`): `{"mcpServers":{"vibetool-image":{"url":"https://app.vibetool.org/mcp/image","headers":{"Authorization":"Bearer ${env:VIBETOOL_API_KEY}"}}}}`

Codex (`~/.codex/config.toml`): `[mcp_servers.vibetool-image]` with `url = "https://app.vibetool.org/mcp/image"` and `bearer_token_env_var = "VIBETOOL_API_KEY"`.

The Claude Code plugin (`/plugin marketplace add Vibe-Tool-Org/vibetool-image-api-skill`, then `/plugin install vibetool-image-api@vibetool-image-api`) adds the skill and the connection and asks for the key once.

## Tools

- `get_account_status {}`: `plan_active`, `plan`, `plan_expires_at`, key limits (`requests_per_minute`, `daily_quota`, whether allowed IPs / sites are set). No key value is returned.
- `list_image_styles {}`: `default_style`, `default_ratio`, `styles` (`id`, `label`), `ratios`.
- `generate_image {prompt, style?, ratio?, count?, negative_prompt?, character_id?, environment_id?}`: `prompt` 2 to 2000 characters, `ratio` one of `1_1`, `9_16`, `16_9`, `count` 1 to 8, `negative_prompt` up to 1000. Returns `id`, `image_url`, `prompt`, `style`, `ratio`.
- `list_my_images {page?, per_page?}` (up to 50), `get_image {id}`: pictures made with this account, newest first.
- `list_blueprints {type?}`: saved characters, environments and props with ids and the plan's blueprint limit. Empty or unavailable when the feature is off for the plan.

Resources: `overview` and `prompting`. Prompt: `make_image_set {brief, count?}`.

## Results and errors

Success: JSON text plus `structuredContent`. A failed tool has `isError: true` and `{status:false, message, code?}`. Codes: `plan_inactive` (the plan ended), `key_refused` (IP or site not allowed, key expired), `rate_limited` (more than 10 generations a minute on this key). HTTP level: `401` + `WWW-Authenticate` for a missing or wrong key or a key of another product's kind; `429` for the key's per-minute limit or the daily quota.
