# HappyWan Prime

## At a glance

**Alibaba Cloud · Model Studio** · HappyWan Prime · Checked 2026-12-28

API model ID — `happywan-prime`

Release status — Not documented [S1](https://www.alibabacloud.com/help/en/model-studio/happywan-prime)

Alibaba describes the faster variant. A same-resolution quality gain is Not documented by Alibaba. See [the platform comparison](../CONFLICTS.md).

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 2–45 s or automatic | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Resolution | 480p, 720p, 1080p, 4K. HDR only at 4K | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) [S1](https://www.alibabacloud.com/help/en/model-studio/happywan-prime) |
| Aspect ratios | Adaptive, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16. 4K also offers UHD 16:9 and DCI 17:9 | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Prompt length | 25,000 characters, excess truncated | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Audio output | Optional generated audio, default on | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Reference images | 50 images, ≤30 MB each, 240–8000 px per side, ≤8:1 long to short | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Reference videos | 10 videos, ≤200 MB each, 2–45 s each, ≤45 s total | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Reference audio | 10 audio clips, ≤15 MB each, 2–45 s each, ≤45 s total | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) |
| Shared limits and frames | 70 references. First, last or both use a separate mode | [S2](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) [S5](../docs/happywan/happywan.md) [S7](../docs/happywan/HappyWanImageToVideoApi.md) |

## How references work

Model Studio uses `Image 1`, `Video 1` and `Audio 1` in media order, counted independently from one. The prompt guide and ComfyUI also show `@Image1`, `@Video1` and `@Audio1`. A still can specify identity or palette, a clip can transfer movement or blocking, and sound can drive voice or timing. Endpoint stills and reference media cannot share a request. In ComfyUI a reference video must be SDR even for HDR output.

## How to create good references

**Unofficial** — Photograph a neutral face close-up, profile and full outfit for the character sheet. Keep the jacket texture visible in soft light against mid-grey. For polished metal, include a three-quarter product view with unclipped reflections. Capture a wide location plate at the final horizon and isolate the style palette. Export clean high-resolution stills. Omit alternate grades that push skin in opposite directions.

## Prompt structure

Alibaba starts with who, where and what happens, then assigns references. For multiple shots establish the overall look, then give each shot its action, camera and sound.

**Unofficial · original examples**

- **Character consistency** — A welder looks up in a dark workshop. Match the freckles in Image 1 and coveralls in Image 2. A warm reflection crosses her cheek as the camera slides left.
- **Product shot** — A steel dial turns on a black plinth. Match the tooth spacing in Image 1. A narrow softbox reflection sweeps once across the rim. Keep the center dark.
- **Multi-shot scene** — Night shift, amber highlights. Wide on the workshop in Image 1. Cut to the welder from Image 2 lowering her visor. Cut to sparks hitting the floor on the impact from Audio 1. Keep the camera low.

## Common failures and fixes

**Unofficial** — If HDR fails, check the selected variant, resolution and dynamic range together. If reflections blow out, simplify the lighting reference. Verify on a display that supports the delivery format.

## Best for / avoid for

**Unofficial**

- **Best for** — Fast iteration on a long scene or a 4K HDR master through Model Studio.
- **Avoid for** — Assuming every reseller exposes 4K, or promising sharper results at identical settings.

## Sources

- [S1 · Alibaba • Prime model](https://www.alibabacloud.com/help/en/model-studio/happywan-prime)
- [S2 · Alibaba • HappyWan API](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference)
- [S3 · Alibaba • HappyWan workflows](https://www.alibabacloud.com/help/en/model-studio/happywan-guide)
- [S4 · Alibaba • HappyWan prompting](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-prompt-guide)
- [S5 · ComfyUI • happywan](../docs/happywan/happywan.md)
- [S6 · ComfyUI • HappyWanReferenceToVideoApi](../docs/happywan/HappyWanReferenceToVideoApi.md)
- [S7 · ComfyUI • HappyWanImageToVideoApi](../docs/happywan/HappyWanImageToVideoApi.md)
- [S8 · Cloudflare • Third-party Prime listing](https://developers.cloudflare.com/ai/models/alibaba/happywan-prime/)
