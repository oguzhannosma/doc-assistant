# Muse Video 2.0

## At a glance

**Meta** · Muse Video 2.0 · Checked 2026-12-28

API model ID — `muse-video-2.0`

Release status — Not documented [S1](https://dev.meta.ai/docs/muse-video)

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 4–30 s per clip | [S1](https://dev.meta.ai/docs/muse-video) |
| Resolution | 720p at 24 fps | [S1](https://dev.meta.ai/docs/muse-video) |
| Aspect ratios | 21:9, 16:9, 4:3, 1:1, 3:4, 9:16 | [S1](https://dev.meta.ai/docs/muse-video) |
| Prompt length | 1–32,000 characters, nonblank | [S2](https://dev.meta.ai/docs/api-reference/videos/schemas) |
| Audio output | Native audio | [S1](https://dev.meta.ai/docs/muse-video) |
| Reference images | 20 images, ≤50,000,000 bytes each, 16–16,384 px per side | [S1](https://dev.meta.ai/docs/muse-video) [S2](https://dev.meta.ai/docs/api-reference/videos/schemas) |
| Reference videos | 5 videos, ≥4 s each, ≤30 s combined including continuation. URL ≤50 MiB, file ID ≤192 MiB, ≤640 MiB total | [S1](https://dev.meta.ai/docs/muse-video) [S2](https://dev.meta.ai/docs/api-reference/videos/schemas) |
| Reference audio | 5 audio clips, ≤128 MiB combined. Per-file size Not documented | [S1](https://dev.meta.ai/docs/muse-video) [S2](https://dev.meta.ai/docs/api-reference/videos/schemas) |
| Shared limits and frames | Opening image counts within 20. Separate last-frame parameter Not documented | [S1](https://dev.meta.ai/docs/muse-video) [S4](../docs/muse-video-2/muse-video-2.md) |

## How references work

Tags are case-sensitive. `@Image1`, `@Video1` and `@Audio1` point to the first item of each array. Names follow array order, so the second still is `@Image2`. A still can define a character, product, set, look or starting frame. In ComfyUI the first connected picture starts the shot. Use a video for an edit or camera move and audio for a voice. For continuation use `previous_video` and describe the next action. See [the count and file-size differences](../CONFLICTS.md).

## How to create good references

**Unofficial** — For continuity, make a character sheet with front, profile and back views under soft neutral light. Export a face close-up and full outfit on a plain background. Keep a clean product angle, wide location plate and separate style crop. Prepare an opening still at the exact output framing, such as 1280×720 for landscape 16:9. Reuse the same crops on later shots. Remove competing faces or alternate costumes.

## Prompt structure

Meta leads with the actor, place, action and camera. Name the speaker and quote the exact words. On a continuation describe only the new beat.

**Unofficial · original examples**

- **Character consistency** — The cartographer from @Image1 waits in the room from @Image2. Keep her asymmetric fringe. Pan as she looks up. In the voice of @Audio1 she says “It moved.”
- **Product shot** — Start on @Image1. Preserve the globe’s brass meridian. A shaft of sun travels along the equator. Match only the slow push from @Video1. A faint axle squeak.
- **Multi-shot scene** — Open wide on the chart room from @Image1. Cut to the cartographer from @Image2 pinning a map. Cut overhead as her pencil draws a route. Paper rustles.

## Common failures and fixes

**Unofficial** — A missing tag can reject the request. Renumber after removing an image. For rejected footage, match an exact output size and 24 fps and bake any rotation into the pixels. For drifting identity, resupply the portrait on each continuation.

## Best for / avoid for

**Unofficial**

- **Best for** — Dialogue and connected 720p scenes with reusable cast and voice references.
- **Avoid for** — A native 4K master or a separately pinned final still.

## Sources

- [S1 · Meta • Muse Video 2 creation and prompting](https://dev.meta.ai/docs/muse-video)
- [S2 · Meta • Video request schema](https://dev.meta.ai/docs/api-reference/videos/schemas)
- [S3 · Meta • Model catalog](https://dev.meta.ai/docs/models)
- [S4 · ComfyUI • muse-video-2](../docs/muse-video-2/muse-video-2.md)
