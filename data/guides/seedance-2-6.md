# Seedance 2.6

## At a glance

**ByteDance · BytePlus ModelArk** · Seedance 2.6 · Checked 2026-12-28

API model ID — `dreamina-seedance-2-6-261215`

Release status — Not documented [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6)

This is the full model identifier. Flash has separate output and reference limits. See [conflicts](../CONFLICTS.md).

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 4–30 s | [S2](https://docs.byteplus.com/en/docs/ModelArk/model-list) [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6) |
| Resolution | 720p, 1080p, 4K | [S2](https://docs.byteplus.com/en/docs/ModelArk/model-list) [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6) |
| Aspect ratios | Adaptive, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16 | [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6) [S5](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md) |
| Prompt length | Not documented | [S3](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) |
| Audio output | Optional synchronized audio | [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6) [S5](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md) |
| Reference images | 30 images, each <30 MB, 300–6000 px per side | [S3](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S4](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial) [S5](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md) |
| Reference videos | 10 videos, ≤200 MB each, 2–30 s each, ≤30 s total | [S3](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S4](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial) |
| Reference audio | 10 audio clips, ≤15 MB each, 2–30 s each, ≤30 s total | [S3](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S4](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial) |
| Shared limits and frames | 50 references overall. Body ≤64 MB. First or first + last in separate mode | [S1](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6) [S3](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) [S6](../docs/seedance-2-5/ByteDance2FirstLastFrameNode.md) |

## How references work

For ModelArk, the joint series tutorial uses `@Image 1`, `@Video 1`, `@Audio 1`. Count each type from one in request order. The ComfyUI tutorial spells them `@image1`, `@video1`, `@audio1`. Images anchor appearance or set design, clips can supply a move or an edit target, and sound can drive timing or voice. Audio can stand alone. Endpoint frames use a different mode, so they cannot top up the reference budget.

## How to create good references

**Unofficial** — For a long dolly shot, align the front and profile panels on a character sheet. Export a face close-up and full outfit against neutral grey under one soft key. Shoot the product square-on and at a three-quarter angle. Use a wide location plate with a clear path through it. Keep the style swatch free of faces. Use sharp originals near delivery resolution. Drop portraits with competing hairlines before adding another angle.

## Prompt structure

BytePlus orders the subject and event before the setting and look. Then describe camera movement or cuts and finish with sound. Give every reference one stated job.

**Unofficial · original examples**

- **Character consistency** — Keep the courier’s face from @Image 1 and ochre overalls from @Image 2. She threads between market stalls. Track backwards at eye level. Canvas flaps in the breeze.
- **Product shot** — Use @Image 1 for the kettle’s lid and enamel. Copy only the slow push from @Video 1. Steam lifts against a dark tiled wall. A quiet metal click.
- **Multi-shot scene** — Wide view of the empty observatory from @Image 1. Cut to the courier from @Image 2 opening the dome. Follow her gaze to the stars. Time the opening to the clunk in @Audio 1.

## Common failures and fixes

**Unofficial** — If a clip changes the set, narrow its role to camera movement. If an edit fails, use adaptive framing and automatic length. For 480p drafts choose a route that lists 480p.

## Best for / avoid for

**Unofficial**

- **Best for** — Long tracking moves, detailed sets and high-resolution finishing.
- **Avoid for** — A base-model 480p preview or a forced crop during an edit.

## Sources

- [S1 · BytePlus • Seedance 2.6 and 2.5 tutorial](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-6)
- [S2 · BytePlus • Model IDs and output matrix](https://docs.byteplus.com/en/docs/ModelArk/model-list)
- [S3 · BytePlus • Create a video task](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api)
- [S4 · BytePlus • Video generation inputs](https://docs.byteplus.com/en/docs/modelark/video-generation-tutorial)
- [S5 · ComfyUI • ByteDance2ReferenceNodeV2](../docs/seedance-2-5/ByteDance2ReferenceNodeV2.md)
- [S6 · ComfyUI • ByteDance2FirstLastFrameNode](../docs/seedance-2-5/ByteDance2FirstLastFrameNode.md)
- [S7 · ComfyUI • seedance-2-6](../docs/seedance-2-6/seedance-2-6.md)
