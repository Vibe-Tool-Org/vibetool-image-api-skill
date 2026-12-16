---
name: vibetool-image-api
description: Make AI images with the VibeTool AI Image Generator API (app.vibetool.org) through its MCP server or REST API, using the customer's own vt_ API key and plan. Use when the user mentions VibeTool image generation, the AI Image Generator API, a vt_ API key, X-Vibe-Api-Key, generating pictures for an app or website, saved characters or environments (blueprints) for consistent images, or connecting an AI agent to VibeTool image generation.
---

# VibeTool AI Image Generator API

Text to image with many styles and three ratios. The customer subscribes to a plan, makes one API key in the dashboard, and uses it from code (REST) or from an AI agent (MCP). Every call uses the customer's plan and the key's limits.

- Dashboard: https://app.vibetool.org/dashboard/ai-image-generator-api (tabs: Image studio, Library, Blueprints, API keys & usage, MCP & skills, Documentation)
- MCP server: `https://app.vibetool.org/mcp/image`, header `Authorization: Bearer vt_...`
- REST: `POST https://app.vibetool.org/api/image/generate`, header `X-Vibe-Api-Key: vt_...` or `Authorization: Bearer vt_...`
- Guide: https://app.vibetool.org/mcp

## Step 0: get access without exposing the key

1. Ask for the key only through the customer's usual secret route: an environment variable such as `VIBETOOL_API_KEY`, a git-ignored `.env`, or the MCP client's own header setting. Do not ask them to paste it into the chat. Never print it, log it or write it into a committed file.
2. No key yet? The customer needs an active plan, then: dashboard, tab "API keys & usage", "Generate API Key". It is shown once. "Regenerate" replaces the old key. Agents cannot do this.
3. Prefer the MCP tools when the `vibetool-image` server is connected (see `references/mcp.md`). Otherwise use the REST API (`references/rest-api.md`).

## Workflow

1. **Check the account.** MCP `get_account_status`: is the plan active, when does it end, what are the key's limits.
2. **Pick style and ratio.** `list_image_styles` returns style ids and the ratios `1_1` (square), `9_16` (portrait), `16_9` (landscape). Choose one style for a whole set so pictures match.
3. **Write the prompt** with `references/prompting.md`: subject, setting, light, mood, art direction. Use `negative_prompt` for things to keep out.
4. **Generate.** `generate_image` returns the picture URL (several seconds per call). For consistent characters, save a character blueprint in the dashboard (tab Blueprints) and pass its id as `character_id` (and `environment_id`).
5. **Check the result** by opening or downloading the URL. Find old pictures with `list_my_images` / `get_image`.
6. **Handle errors** using `references/troubleshooting.md`.

## Rules that are easy to get wrong

- **One key, one product.** A key made in the Image dashboard works on the Image server and Image REST routes only through MCP; it does not work on the audio or SFX MCP servers.
- **Every call counts.** Calls count toward the key's per-minute limit and optional daily quota; the MCP server also caps image generations at 10 a minute per key. Generate what is needed, not "a few extra to choose from", unless asked. Do not loop on failures.
- **Images take time.** A call can take several seconds. Do not fire parallel bursts.
- **Do not retry a plan or limit error** (402, 429): tell the user what it means and what they can do.
- **Content rules apply.** No illegal content, no real people in harmful or deceptive ways. The plan's content filters apply and cannot be turned off by an agent.
- **No destructive actions.** There are no tools to delete images or blueprints, change keys, billing or the plan. Say so if asked, and point to the dashboard.
- **Provider details are hidden.** Error messages are short and plain on purpose.

## Before you finish

- The key is read from configuration and appears nowhere in the diff, logs or chat.
- Every REST call checks `ok` and handles 401, 402, 403, 422 and 429 with a clear message.
- The user knows what only they can do: make or regenerate the key, renew the plan, save blueprints.

## Reference files

- `references/mcp.md`: connecting, tools and what they return
- `references/rest-api.md`: REST routes, parameters, responses and code samples
- `references/prompting.md`: how to write prompts and choose style and ratio
- `references/troubleshooting.md`: errors and limits
