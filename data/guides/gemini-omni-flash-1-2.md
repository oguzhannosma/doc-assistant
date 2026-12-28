# Gemini Omni Flash 1.2

## At a glance

**Google** · Gemini Omni Flash 1.2 · Checked 2026-12-28

API model ID — `gemini-omni-1.2-flash`

Release status — Stable [S1](https://ai.google.dev/gemini-api/docs/models/gemini-omni-1.2-flash)

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 3–15 s. Two-frame interpolation 3–10 s. Extend 3–10 s per turn to 30 s total | [S2](https://ai.google.dev/gemini-api/docs/omni) [S3](https://ai.google.dev/gemini-api/docs/video) |
| Resolution | 360p, 720p, upscaled 1080p or 4K | [S2](https://ai.google.dev/gemini-api/docs/omni) [S1](https://ai.google.dev/gemini-api/docs/models/gemini-omni-1.2-flash) |
| Aspect ratios | 16:9, 9:16 | [S2](https://ai.google.dev/gemini-api/docs/omni) |
| Prompt length | Text-only cap Not documented. 131,072 input tokens overall | [S1](https://ai.google.dev/gemini-api/docs/models/gemini-omni-1.2-flash) |
| Audio output | Native synchronized audio | [S2](https://ai.google.dev/gemini-api/docs/omni) |
| Reference images | 6 images, ≤3 per character for ≤2 characters. File size Not documented | [S2](https://ai.google.dev/gemini-api/docs/omni) |
| Reference videos | New clips only. For 3–10 s use ≤3 videos, for 11–15 s use ≤1. Each ≤3 s. File size Not documented | [S2](https://ai.google.dev/gemini-api/docs/omni) |
| Reference audio | Audio references unsupported | [S2](https://ai.google.dev/gemini-api/docs/omni) |
| Shared limits and frames | Interpolation uses 2 ordered frames. Counting against the separate reference budget is Not documented | [S2](https://ai.google.dev/gemini-api/docs/omni) [S5](../docs/gemini-omni-flash-1-2/GeminiVideoOmniV2.md) |

## How references work

Send ordered media with natural-language instructions. A required `@` syntax is Not documented. Name each subject or refer to the first and second images. For interpolation supply the opening picture then the end. Use reference mode for likeness. Audio in reference footage is ignored. Editing a source video is a separate operation. The ComfyUI widget exposes more inputs than the Gemini API guarantees. See [conflicts](../CONFLICTS.md).

## How to create good references

**Unofficial** — Make a front and three-quarter character sheet. Crop a face close-up, profile and full outfit under neutral light on a plain background. Keep a clear product view and a wide plate with the intended horizon. If a separate style example crowds out identity, describe the palette in words. Match the destination framing and preserve facial detail. Trim a video to one expression or gesture.

## Prompt structure

Google recommends explicitly requesting an unbroken take when needed. A fixed prompt order is Not documented. **Unofficial** — identify assets, action, camera, cut policy and sound.

**Unofficial · original examples**

- **Character consistency** — Use the first image for the pilot’s face and the second for her olive jacket. She pulls on headphones. Stay in one continuous close-up. Soft cabin hum.
- **Product shot** — The attached altimeter must retain its white markings. The needle dips as the lens moves closer. Keep the dial face square to the camera. Add a muted rattle.
- **Multi-shot scene** — Establish the airfield in the first photo. Cut inside to the pilot from the second. Cut to a windsock twisting in the same gust. Let the wind carry across the cut.

## Common failures and fixes

**Unofficial** — For unwanted cuts, request a single continuous shot. For rejected interpolation, shorten the transition. A reference clip cannot provide a soundtrack. Describe the sound separately. Google lists regional restrictions on editing or extending uploaded footage.

## Best for / avoid for

**Unofficial**

- **Best for** — Conversational revisions, short transitions and extending a generated shot.
- **Avoid for** — Voice cloning from an uploaded reference or treating the upscaled modes as native 4K.

## Sources

- [S1 · Google • Omni 1.2 Flash model card](https://ai.google.dev/gemini-api/docs/models/gemini-omni-1.2-flash)
- [S2 · Google • Omni API, limitations and prompting](https://ai.google.dev/gemini-api/docs/omni)
- [S3 · Google • Gemini video overview](https://ai.google.dev/gemini-api/docs/video)
- [S4 · ComfyUI • gemini-omni-flash-1-2](../docs/gemini-omni-flash-1-2/gemini-omni-flash-1-2.md)
- [S5 · ComfyUI • GeminiVideoOmniV2](../docs/gemini-omni-flash-1-2/GeminiVideoOmniV2.md)
