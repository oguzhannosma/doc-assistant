# Kling 4.5 Preview

## At a glance

**Kuaishou · Kling AI** · Kling 4.5 Preview · Checked 2026-12-28

API model ID — `kling-4.5-preview` (route suffix)

Release status — Preview [S1](https://kling.ai/document-api/api/video/4-5-preview/image-to-video)

Kling identifies the model through the route. A separate model field is Not documented.

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 3–45 s | [S1](https://kling.ai/document-api/api/video/4-5-preview/image-to-video) [S3](https://kling.ai/feature/kling-4-5-preview) |
| Resolution | 480p draft or 1080p | [S1](https://kling.ai/document-api/api/video/4-5-preview/image-to-video) [S6](../docs/kling-4-5-preview/Kling45ImageToVideoNode.md) |
| Aspect ratios | Adaptive, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16. Frame mode follows first frame | [S1](https://kling.ai/document-api/api/video/4-5-preview/image-to-video) |
| Prompt length | API ≤52,000 English or ≤22,000 non-English characters. Mixed E/52000 + N/22000 ≤ 1. ComfyUI tutorial 16,000 tokens | [S1](https://kling.ai/document-api/api/video/4-5-preview/image-to-video) [S5](../docs/kling-4-5-preview/kling-4-5-preview.md) |
| Audio output | Generated dialogue and effects | [S3](https://kling.ai/feature/kling-4-5-preview) [S6](../docs/kling-4-5-preview/Kling45ImageToVideoNode.md) |
| Reference images | API 1–9 references OR first frame with optional last, ≤30 MB each, ≥300 px per side, 2:5 to 5:2 | [S1](https://kling.ai/document-api/api/video/4-5-preview/image-to-video) |
| Reference videos | No video reference field in this route | [S1](https://kling.ai/document-api/api/video/4-5-preview/image-to-video) |
| Reference audio | No audio reference field in this route | [S1](https://kling.ai/document-api/api/video/4-5-preview/image-to-video) |
| Shared limits and frames | API modes exclusive. ComfyUI Image node documents first, last or both, no free references | [S1](https://kling.ai/document-api/api/video/4-5-preview/image-to-video) [S6](../docs/kling-4-5-preview/Kling45ImageToVideoNode.md) [S7](../docs/kling-4-5-preview/Kling45TextToVideoNode.md) |

## How references work

For API multi-image input set `type=refer_image` and a unique `id` per image. Mention each as `@id` and say what to borrow. For example, `face` becomes `@face`. These are assigned names, not automatic numbers. In frame mode send first then last. Last alone is unsupported by this API. The ComfyUI node documents a last-only input even though the direct API rejects it. ComfyUI uses `@Image1` and `@Image2` for the connected frames. See [conflicts](../CONFLICTS.md).

## How to create good references

**Unofficial** — For frame mode, prepare a single clean opening image at delivery aspect and a compatible ending pose. Keep the character sheet off camera. For API references extract a front face close-up and three-quarter outfit view under soft neutral light. Give the product its own plain backdrop. Supply a wide location view and a face-free style sample. Keep each side at least 300 px and the width/height between 2:5 and 5:2 per the API. Remove near-identical angles if a grid flashes at the start.

## Prompt structure

Kling’s feature guide describes an initial situation, a sequence of actions, camera direction and timed sound. A mandatory order is Not documented. The examples below use custom API IDs.

**Unofficial · original examples**

- **Character consistency** — @face sets the mechanic’s features. @coat supplies the patched jacket. She ducks under the wing and straightens into a close-up. Stay with her face. Rain taps the hangar roof.
- **Product shot** — Keep the contours of @radio. Use @bench only for the surface. The tuning needle slides to the right as the camera moves close. One burst of static.
- **Multi-shot scene** — Open wide on @hangar. The mechanic from @face signals to the pilot. Cut to the wheel beginning to turn, then back to her grin as the engine catches.

## Common failures and fixes

**Unofficial** — If a request rejects an extra image, check whether you already supplied a first frame. If generated footage begins on a contact sheet, inspect and trim that lead-in. For a fixed ending in ComfyUI, supply both endpoints.

## Best for / avoid for

**Unofficial**

- **Best for** — Extended dialogue and action with a planned opening or API image roles.
- **Avoid for** — Importing a motion clip or combining a fixed first frame with free image references.

## Sources

- [S1 · Kling • 4.5 Preview image API](https://kling.ai/document-api/api/video/4-5-preview/image-to-video)
- [S2 · Kling • 4.5 Preview text API](https://kling.ai/document-api/api/video/4-5-preview/text-to-video)
- [S3 · Kling • 4.5 Preview workspace and prompting](https://kling.ai/feature/kling-4-5-preview)
- [S4 · Kling • 4.5 Preview API overview](https://kling.ai/document-api/api/video/4-5-preview)
- [S5 · ComfyUI • kling-4-5-preview](../docs/kling-4-5-preview/kling-4-5-preview.md)
- [S6 · ComfyUI • Kling45ImageToVideoNode](../docs/kling-4-5-preview/Kling45ImageToVideoNode.md)
- [S7 · ComfyUI • Kling45TextToVideoNode](../docs/kling-4-5-preview/Kling45TextToVideoNode.md)
