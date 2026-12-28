# Seedance 2.0

## At a glance

**ByteDance · BytePlus ModelArk** · Seedance 2.0 · Checked 2026-12-28

API model ID — `dreamina-seedance-2-0-260128`

Release status — Not documented [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-0)

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 4–15 s | [S3](https://docs.byteplus.com/en/docs/ModelArk/model-list) [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-0) |
| Resolution | 480p, 720p, 1080p, 4K | [S3](https://docs.byteplus.com/en/docs/ModelArk/model-list) [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-0) |
| Aspect ratios | Adaptive, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16 | [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-0) [S6](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md) |
| Prompt length | Not documented | [S4](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) |
| Audio output | Optional synchronized audio | [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-0) [S6](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md) |
| Reference images | 9 images, each <30 MB, 300–6000 px per side | [S4](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S5](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial) [S6](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md) |
| Reference videos | 3 videos, ≤200 MB each, 2–15 s each, ≤15 s total | [S4](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S5](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial) |
| Reference audio | 3 audio clips, ≤15 MB each, 2–15 s each, ≤15 s total | [S4](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S5](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial) |
| Shared limits and frames | 15 references overall. Body ≤64 MB. First or first + last in separate mode | [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-0) [S4](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S7](../docs/seedance-2-5/ByteDance2FirstLastFrameNode.md) |

## How references work

Use `Image 1`, `Video 1`, `Audio 1`. Each type has its own one-based sequence in the request. Bind face or props to an image, choreography or a camera path to a video and voice or rhythm to audio. Include a visual reference with audio. Frame requests use the opening still and optional ending still separately from the mixed inputs. In reference mode you can ask for Image 1 to open the shot. It still uses an image slot and is a softer instruction than a first-frame input.

## How to create good references

**Unofficial** — Make a character sheet with front and three-quarter views at matched scale. Pick a sharp face close-up and an outfit view on a plain background in diffuse light. Use a separate product silhouette, a wide location plate and a small style study only when each adds information. Export at the target crop and enough resolution to see eye and fabric detail. Remove conflicting wardrobe shots before testing motion.

## Prompt structure

The 2.0 guide develops subject and action first, then surroundings, lighting, camera, treatment and constraints. For a transfer, name the source and what carries over.

**Unofficial · original examples**

- **Character consistency** — The diver from Image 1 pulls on the red gloves in Image 2 at a dock. Late sun. Push towards the face and keep the same freckles.
- **Product shot** — Use the compass in Image 1. Follow only the rotation in Video 1. A narrow reflection travels across the glass. Keep all engravings still.
- **Multi-shot scene** — Wide on the pier in Image 1. Cut to the diver from Image 2 dropping the compass. Underwater close-up as it sinks. Follow the splash timing in Audio 1.

## Common failures and fixes

**Unofficial** — If the request fails with just a sound clip, add a relevant image. For face drift, reduce the camera turn and replace the weakest angle. Split a longer action at a natural cut.

## Best for / avoid for

**Unofficial**

- **Best for** — A short action driven by a small, well-labelled reference set.
- **Avoid for** — Audio-only reference generation or a continuous take longer than the documented duration.

## Sources

- [S1 · BytePlus • 2.0 tutorial](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-0)
- [S2 · BytePlus • 2.0 prompting](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-0-prompt-guide)
- [S3 · BytePlus • Model IDs and output matrix](https://docs.byteplus.com/en/docs/ModelArk/model-list)
- [S4 · BytePlus • Create a video task](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api)
- [S5 · BytePlus • Video generation inputs](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial)
- [S6 · ComfyUI • ByteDance2ReferenceNodeV2](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md)
- [S7 · ComfyUI • ByteDance2FirstLastFrameNode](../docs/seedance-2-5/ByteDance2FirstLastFrameNode.md)
- [S8 · ComfyUI • seedance-2-0](../docs/seedance-2-0/seedance-2-0.md)
