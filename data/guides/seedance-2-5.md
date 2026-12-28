# Seedance 2.5

## At a glance

**ByteDance · BytePlus ModelArk** · Seedance 2.5 · Checked 2026-12-28

API model ID — `dreamina-seedance-2-5-260628`

Release status — Not documented [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6)

Draft and Flash are distinct workflows. The [Draft tutorial](../docs/seedance-2-5/seedance-2-5-draft.md) documents the handoff.

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 4–30 s | [S2](https://docs.byteplus.com/en/docs/ModelArk/model-list) [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6) |
| Resolution | 480p, 720p, 1080p, 4K | [S2](https://docs.byteplus.com/en/docs/ModelArk/model-list) [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6) |
| Aspect ratios | Adaptive, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16 | [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6) [S5](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md) |
| Prompt length | Not documented | [S3](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) |
| Audio output | Optional synchronized audio | [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6) [S5](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md) |
| Reference images | 30 images, each <30 MB, 300–6000 px per side | [S3](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S4](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial) [S5](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md) |
| Reference videos | 10 videos, ≤200 MB each, 2–30 s each, ≤30 s total | [S3](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S4](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial) |
| Reference audio | 10 audio clips, ≤15 MB each, 2–30 s each, ≤30 s total | [S3](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S4](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial) |
| Shared limits and frames | 50 references overall. Body ≤64 MB. First or first + last in separate mode | [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6) [S3](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S6](../docs/seedance-2-5/ByteDance2FirstLastFrameNode.md) |

## How references work

The 2.5 prompting guide uses `Image 1`, `Video 1` and `Audio 1`, ordered separately by upload type from one. The joint tutorial also illustrates spaced tags with @. Assign images to cast and sets, a video to timing, blocking or editing, and audio to the voice or beat. Audio alone is supported. First and last frames belong to frame generation, outside the mixed reference mode.

## How to create good references

**Unofficial** — Build a clean front, side and back character sheet. Crop a face close-up and a full outfit with visible shoes. Keep the same soft side light on a plain wall. Photograph the product straight on and partly turned. Match the location plate’s horizon to the blockout. Add a separate color study for style. Export clean crops at the intended frame size. Remove storyboard panels that contradict the camera path.

## Prompt structure

BytePlus orders the subject and event before the setting and look. Then describe camera movement or cuts and finish with sound. Give every reference one stated job.

**Unofficial · original examples**

- **Character consistency** — The gardener in Image 1 keeps the hat and coat from Image 2. Follow the walking pace in Video 1 through a glasshouse. Sunlight breaks through mist. Footsteps on gravel.
- **Product shot** — The lamp from Image 1 unfolds on a pale oak desk. Use Video 1 for the hinge motion only. Locked lens, amber light, soft switch click.
- **Multi-shot scene** — Match the blocking in Video 1. First follow the gardener from Image 1 down the aisle. Cut overhead as she opens a seed tin. Return to her face as rain begins.

## Common failures and fixes

**Unofficial** — For changing camera paths, simplify the blockout. For failed draft conversion, connect only a genuine 2.5 Draft task ID to Draft to Final. The ComfyUI draft is 480p and the final options are 1080p or 4K.

## Best for / avoid for

**Unofficial**

- **Best for** — Testing blocking in Draft before committing to a higher-resolution take.
- **Avoid for** — A final render from an ordinary generation ID.

## Sources

- [S1 · BytePlus • Seedance 2.6 and 2.5 tutorial](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6)
- [S2 · BytePlus • Model IDs and output matrix](https://docs.byteplus.com/en/docs/ModelArk/model-list)
- [S3 · BytePlus • Create a video task](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api)
- [S4 · BytePlus • Video generation inputs](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial)
- [S5 · ComfyUI • ByteDance2ReferenceNodeV2](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md)
- [S6 · ComfyUI • ByteDance2FirstLastFrameNode](../docs/seedance-2-5/ByteDance2FirstLastFrameNode.md)
- [S7 · BytePlus • 2.5 prompting](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-5-prompt-guide)
- [S8 · ComfyUI • seedance-2-5](../docs/seedance-2-5/seedance-2-5.md)
- [S9 · ComfyUI • seedance-2-5-draft](../docs/seedance-2-5/seedance-2-5-draft.md)
