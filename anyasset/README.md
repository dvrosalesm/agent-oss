# AnyAsset

Unified HTTP API for searching stock media (images, video, audio, icons, 3D models) across 16+ providers. Returns normalized JSON with preview URLs, download links, license info, and attribution.

**Base URL:** `https://anyasset.dev`

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/search` | Primary search endpoint |
| `GET` | `/sources` | List available providers and asset types |
| `GET` | `/playground` | Browser-based testing interface |
| `GET` | `/status` | Provider status table |
| `GET` | `/health` | Health check |
| `GET` | `/llms.txt` | LLM/agent integration context |

## Search Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `q` | Yes | Search query (1-500 chars) |
| `type` | No | Asset category: `image`, `vector`, `icon`, `video`, `audio`, `model3d` (comma-separated) |
| `sources` | No | Comma-separated provider IDs to limit results |
| `limit` | No | Results per provider (default 20, max 100) |
| `page` | No | Pagination hint (default 1, max 1000) |
| `requiresAttribution` | No | Filter for attribution-free assets |
| `commercialUse` | No | Filter for commercial-use allowance |

## Example

```
GET https://anyasset.dev/search?q=tree&type=image&sources=openverse&limit=10
```

## Response Fields

Each result object includes:

- `downloadUrl` — Asset URL (direct file if `contentType` is populated; HTML page if empty)
- `previewUrl` — Thumbnail for UI display
- `creditLine` — Single-line attribution text
- `license` — License object with normalized fields
- `requiresAttribution` — Whether attribution is required
- `commercialUseAllowed` — Whether commercial use is allowed
- `sourceUrl` — Canonical provider page

## Available Sources

| Provider | Asset Types |
|----------|-------------|
| Curated | model3d, image, vector, icon, video, audio |
| Openverse | image |
| Openverse (audio) | audio |
| Wikimedia Commons | image, vector, video |
| Iconify | icon |
| Sketchfab | model3d |
| Poly Haven | model3d |
| Khronos glTF Samples | model3d |
| Curated GLB | model3d |
| CGTrader | model3d |
| Unsplash | image |
| Pexels | image, video |
| Pixabay | image, video, vector |
| Flickr | image |
| Iconfinder | icon |
| Flaticon | icon |
| Freepik | image, vector, icon |

## Common Query Patterns

- **CC-licensed photos:** `?q=...&type=image&sources=openverse,commons`
- **SVG icons:** `?q=...&type=icon&sources=iconify`
- **Direct 3D files:** `?q=...&type=model3d&sources=curated,khronos_samples,curated_glb`

## Usage Notes

- Always display `creditLine`, `requiresAttribution`, and `license` when presenting results to users
- Route URLs with empty `contentType` to browser viewing rather than direct file downloads
- No authentication required
