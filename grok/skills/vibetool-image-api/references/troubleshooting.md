# Troubleshooting

Run `get_account_status` first when anything is refused.

| Symptom | Cause | What to do |
|---|---|---|
| 401, "Missing API key" / "Invalid or revoked" | No key, wrong key, or a key from another product | Check the header (`Authorization: Bearer vt_...`). Make or regenerate the key in the Image dashboard. |
| 402, "plan behind this API key is not active" | The plan ended or was refunded | The customer renews at app.vibetool.org. Do not retry. |
| 403, "not allowed from here" | The key has allowed IPs or sites and this caller is not on the list | The customer edits the restrictions or uses an allowed machine. |
| 429, per-minute limit | Too many calls | Wait 60 seconds. Reduce parallel calls. |
| 429, daily quota | The key's daily quota is used | Wait until tomorrow, or the customer raises the quota. |
| `rate_limited` from `generate_image` | More than 10 generations a minute on the key | Slow down. |
| "The generation service is busy or unavailable" | The image service is overloaded | Try again in a minute. Do not loop. |
| `isError` with a validation message | Prompt too short or long, bad ratio or style id, count over 8 | Fix the input (see `mcp.md`). |
| Empty `list_blueprints` | The feature is off for the plan or no blueprints are saved | Save blueprints in the dashboard, tab Blueprints. |

Keys: if a key may have leaked, the customer regenerates it in the dashboard at once (this revokes the old one).
