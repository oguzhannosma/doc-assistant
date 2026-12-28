# Wan 3.0

## At a glance

**Alibaba Cloud · Model Studio** · Wan 3.0 · Checked 2026-12-28

API model ID — `wan3.0-video`

Release status — Not documented [S1](https://www.alibabacloud.com/help/en/model-studio/wan3-0-video)

Standard Wan 3.0 only. HappyWan uses a different model ID and input budget.

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 2–30 s without video. Input video + output ≤30 s | [S2](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference) [S6](../docs/wan-3-0/Wan3ReferenceToVideoApi.md) |
| Resolution | 480p, 720p, 1080p | [S2](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference) |
| Aspect ratios | Adaptive, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16 | [S2](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference) |
| Prompt length | 20,000 characters, excess truncated | [S2](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference) |
| Audio output | Optional generated audio, default on | [S2](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference) |
| Reference images | 10 images, ≤20 MB each | [S2](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference) [S3](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-guide) |
| Reference videos | 5 videos, ≤100 MB each, 1–15 s each, ≤15 s total | [S2](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference) |
| Reference audio | 5 audio clips, ≤15 MB each, 1–15 s each, ≤15 s total | [S2](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference) |
| Shared limits and frames | First or first + last in separate mode. Additional mixed-file cap Not documented | [S3](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-guide) [S2](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference) |

## How references work

In Model Studio use `Image 1`, `Video 1`, `Audio 1`, counted independently by type in array order. In ComfyUI use `@Image1`, `@Video1`, `@Audio1`. A picture establishes appearance, a clip can drive pose, rhythm or camera, and audio can steer speech or sound. Frame tasks exclude mixed references including audio.

## How to create good references

**Unofficial** — Pair a front and side character sheet with an isolated face close-up and full outfit under neutral lighting. Put the product on a plain contrasting surface. Use one wide location plate and a style sample without people. Export stills near delivery resolution. A short motion excerpt leaves more time for the output than a long one. Remove clips that disagree about the action.

## Prompt structure

Alibaba describes the overall scene, names the references, breaks the action into timed shots, then gives dialogue, sound and the desired mood.

**Unofficial · original examples**

- **Character consistency** — Calm ferry crossing. Use Image 1 for the cyclist and Image 2 for her coat. She lifts a hand to shade her eyes. Side tracking shot. Low engine rumble.
- **Product shot** — Folding bicycle demonstration. Use Image 1 for the hinges and Video 1 for the folding motion. Fixed side view. Two distinct clicks. Clean daylight.
- **Multi-shot scene** — Rainy harbor from Image 1. 0–4 s, wide as the cyclist arrives. 4–7 s, tight on a wet wheel. 7–10 s, rack focus to the departing ferry. Use Audio 1 for the horn.

## Common failures and fixes

**Unofficial** — If an output is too long, subtract the total reference footage from the shared budget. If an audio input disappears, check that the request is in reference mode.

## Best for / avoid for

**Unofficial**

- **Best for** — Short product demonstrations or a storyboard with specific audio cues.
- **Avoid for** — A full 30-second output plus input footage.

## Sources

- [S1 · Alibaba • Wan 3.0 model](https://www.alibabacloud.com/help/en/model-studio/wan3-0-video)
- [S2 · Alibaba • Wan 3.0 API](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference)
- [S3 · Alibaba • Wan 3.0 workflows](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-guide)
- [S4 · Alibaba • Wan 3.0 prompting](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-prompt-guide)
- [S5 · ComfyUI • wan3-0](../docs/wan-3-0/wan3-0.md)
- [S6 · ComfyUI • Wan3ReferenceToVideoApi](../docs/wan-3-0/Wan3ReferenceToVideoApi.md)
- [S7 · ComfyUI • Wan3ImageToVideoApi](../docs/wan-3-0/Wan3ImageToVideoApi.md)
