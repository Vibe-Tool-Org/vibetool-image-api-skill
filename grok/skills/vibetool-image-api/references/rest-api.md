# REST API

Base `https://app.vibetool.org`. Auth: `X-Vibe-Api-Key: vt_...` or `Authorization: Bearer vt_...`. JSON in and out.

| Method and path | Use |
|---|---|
| `POST /api/image/generate` (also `POST /api/generate`) | Make an image |
| `GET /api/image/styles` (also `GET /api/styles`) | Styles, ratios and defaults |
| `GET /api/image/characters` | Character presets |
| `GET /api/image/blueprints`, `POST /api/image/blueprints`, `POST /api/image/blueprints/import`, `POST /api/image/blueprints/compile`, `GET/PATCH/DELETE /api/image/blueprints/{id}` | Saved characters, environments and props (when enabled on the plan) |

## Generate

Body: `prompt` (required, 2 to 2000), `negative_prompt` (or `negative`, up to 1000), `style` (id), `ratio` (`1_1`, `9_16`, `16_9`), `count` (1 to 8), and for blueprints `character_id`, `environment_id`, `prop_ids`, `scene`, `lock_seed`, `include_outfit`.

```bash
curl -X POST https://app.vibetool.org/api/image/generate   -H "X-Vibe-Api-Key: $VIBETOOL_API_KEY" -H "Content-Type: application/json"   -d '{"prompt":"a lighthouse at dawn, watercolor, soft light","ratio":"16_9"}'
```

Response `201`: `{"ok":true,"id":1,"url":"...","image_url":"...","type":"image","prompt":"...","style":..,"ratio":"16_9","media":{...}}`. Failures: `{"ok":false,"error":"..."}`.

```js
const r = await fetch('https://app.vibetool.org/api/image/generate', {
  method: 'POST',
  headers: { 'X-Vibe-Api-Key': process.env.VIBETOOL_API_KEY, 'Content-Type': 'application/json' },
  body: JSON.stringify({ prompt: 'a lighthouse at dawn, watercolor', ratio: '16_9' }),
});
const data = await r.json();
if (!data.ok) throw new Error(data.error);
console.log(data.image_url);
```

Keep the key on the server side. A key in a browser or mobile app can be extracted.

## Status codes

`201` made. `401` no key. `403` invalid, inactive or expired key, missing scope, or IP or site not allowed. `402` the plan behind the key is not active. `422` invalid input. `429` per-minute limit or daily quota. `502` the generation service failed (try again later).
