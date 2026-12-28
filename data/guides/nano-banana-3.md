# Nano Banana 3

## At a glance

**Google** · Nano Banana 3 · Checked 2026-12-28

API model ID — `gemini-nano-banana-3`

Release status — Stable [S1](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3)

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | Not applicable | [S1](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3) |
| Resolution | 1K, 2K, 4K, 8K. 8K requires v1beta per image guide | [S1](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3) [S2](https://ai.google.dev/gemini-api/docs/image-generation) |
| Aspect ratios | 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9, 1:4, 4:1, 1:8, 8:1. ComfyUI also auto | [S2](https://ai.google.dev/gemini-api/docs/image-generation) [S4](../docs/nano-banana-3/GeminiNanoBanana3.md) |
| Prompt length | Text-only cap Not documented. 131,072 input tokens overall | [S1](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3) |
| Audio output | No audio output | [S1](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3) |
| Reference images | 14 total, up to 10 object images and 4 character images. File size Not documented | [S2](https://ai.google.dev/gemini-api/docs/image-generation) |
| Reference videos | Video input supported. Count and size Not documented | [S1](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3) |
| Reference audio | No audio input listed | [S1](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3) |
| Shared limits and frames | No video endpoints. For masked edits ComfyUI targets image 1 | [S4](../docs/nano-banana-3/GeminiNanoBanana3.md) |

## How references work

Create a new still with text, or send ordered images with an edit instruction. Identify each picture by subject or position. A required tag syntax is Not documented. ComfyUI’s `image_1` through `image_14` are connection names. In a masked edit white marks the area to change. Describe what to put there. Count all image inputs when planning the sheet.

## How to create good references

**Unofficial** — Generate a front and profile character sheet on a plain sweep. Reuse an approved face close-up to make an outfit view with the hands clear. Keep one broad light and equal subject scale. Isolate the product at eye level and at the intended grip angle. Generate a wide location plate with empty space for motion. Keep style swatches in separate files. Export individual high-resolution panels for video and match its aspect. Remove repeated angles before the character allowance runs out.

## Prompt structure

Google’s photography template begins with framing, introduces the subject and setting, then specifies light, angle and optics. For edits describe the exact change in context.

**Unofficial · original examples** — The multi-shot example produces a storyboard still.

- **Character consistency** — Full-length studio turnaround of the ranger in the first photo. Front, profile and rear. Preserve her uneven fringe and rust-colored pocket flap. Soft skylight against pale grey, eye level.
- **Product shot** — Edit the first image. In the marked region replace the plain clasp with the brass clasp in the second image. Match the shadow beneath it. Keep the leather grain unchanged.
- **Multi-shot scene** — Draw a wide storyboard row. The ranger crosses a footbridge, spots a brass clasp on the boards, then holds it up against the sky. Use the same scarf in every panel. No captions.

## Common failures and fixes

**Unofficial** — If a jacket edit leaves the old shadow, expand the mask. When a later angle invents facial details, branch again from the approved portrait. Check the API version before requesting the largest output.

## Best for / avoid for

**Unofficial**

- **Best for** — Wide storyboard layouts, local edits and character or object reference packs.
- **Avoid for** — Assuming every one of the image slots can preserve a different person.

## Sources

- [S1 · Google • Nano Banana 3 model card](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3)
- [S2 · Google • Image API, reference limits and prompting](https://ai.google.dev/gemini-api/docs/image-generation)
- [S3 · ComfyUI • nano-banana-3](../docs/nano-banana-3/nano-banana-3.md)
- [S4 · ComfyUI • GeminiNanoBanana3](../docs/nano-banana-3/GeminiNanoBanana3.md)
