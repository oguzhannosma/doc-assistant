# HappyWan

## At a glance

**Alibaba Cloud · Model Studio** · HappyWan · Checked 2026-12-28

API model ID — `happywan`

Release status — Not documented [S1](https://www.alibabacloud.com/help/en/model-studio/happywan)

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 2–45 s or automatic | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Resolution | 480p, 720p, 1080p SDR | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) [S1](https://www.alibabacloud.com/help/en/model-studio/happywan) |
| Aspect ratios | Adaptive, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16 | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Prompt length | 25,000 characters, excess truncated | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Audio output | Optional generated audio, default on | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Reference images | 50 images, ≤30 MB each, 240–8000 px per side, ≤8:1 long to short | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Reference videos | 10 videos, ≤200 MB each, 2–45 s each, ≤45 s total | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Reference audio | 10 audio clips, ≤15 MB each, 2–45 s each, ≤45 s total | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Shared limits and frames | 70 references. First, last or both use a separate mode | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) [S5](../docs/happywan/happywan.md) [S7](../docs/happywan/HappyWanImageToVideoApi.md) |

## How references work

Model Studio uses `Image 1`, `Video 1` and `Audio 1` in media order, counted independently from one. The prompt guide and ComfyUI also show `@Image1`, `@Video1` and `@Audio1`. A still can specify identity or palette, a clip can transfer movement or blocking, and sound can drive voice or timing. Endpoint stills and reference media cannot share a request.

## How to create good references

**Unofficial** — Build a front and profile sheet and export a clear face close-up plus an outfit view on a plain wall. Use soft daylight on both. Show the product both closed and open only if that transition matters. Save a wide location plate and a separate color sample. Use clear crops near output resolution. Many conflicting angles can change a prop between cuts. Choose a single authoritative view per detail.

## Prompt structure

Alibaba starts with who, where and what happens, then assigns references. For multiple shots establish the overall look, then give each shot its action, camera and sound.

**Unofficial · original examples**

- **Character consistency** — A clockmaker waits at a fogged window and pushes back a sleeve. Use Image 1 for her face and Image 2 for the green jacket. Gentle room tone.
- **Product shot** — A pocket watch opens on a wool mat. Keep its bezel from Image 1 and follow the hand motion in Video 1. Push close to the hinge. A dry snap.
- **Multi-shot scene** — Cool dawn in a repair shop. Track past the cabinets from Image 1. Cut to the clockmaker in Image 2 lifting the watch. Cut overhead as her fingers pause on the chime from Audio 1.

## Common failures and fixes

**Unofficial** — When exact framing matters more than a style sample, switch to frame mode. If an upload just under the cap fails in ComfyUI, allow room for re-encoding. Put critical instructions early to avoid truncation.

## Best for / avoid for

**Unofficial**

- **Best for** — Longer scenes with many cast, location and sound references at up to 1080p.
- **Avoid for** — A 4K HDR delivery or a mixed endpoint and reference request.

## Sources

- [S1 · Alibaba • Standard model](https://www.alibabacloud.com/help/en/model-studio/happywan)
- [S2 · Alibaba • HappyWan API](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference)
- [S3 · Alibaba • HappyWan workflows](https://www.alibabacloud.com/help/en/model-studio/happywan-guide)
- [S4 · Alibaba • HappyWan prompting](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-prompt-guide)
- [S5 · ComfyUI • happywan](../docs/happywan/happywan.md)
- [S6 · ComfyUI • HappyWanReferenceToVideoApi](../docs/happywan/HappyWanReferenceToVideoApi.md)
- [S7 · ComfyUI • HappyWanImageToVideoApi](../docs/happywan/HappyWanImageToVideoApi.md)
