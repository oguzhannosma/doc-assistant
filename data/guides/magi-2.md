# MAGI-2

## At a glance

**Sand AI** · MAGI-2 · Checked 2026-12-28

API model ID — `magi-2`

Release status — Not documented [S1](https://platform.sand.ai/docs/create-generation/)

Hosted MAGI-2 only. The [open Preview](https://sand.ai/blog/magi-2-preview/) is separate. See [conflicts](../CONFLICTS.md) for SandBase differences.

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 4–30 s | [S4](https://sand.ai/resource/magi-2-prompt-guide/) [S5](https://sandbase.ai/docs/api-reference/magi-2) |
| Resolution | 1080p | [S3](https://platform.sand.ai/docs/model-pricing/) |
| Aspect ratios | 21:9, 16:9, 4:3, 1:1, 3:4, 9:16. Native API also accepts adaptive | [S4](https://sand.ai/resource/magi-2-prompt-guide/) [S1](https://platform.sand.ai/docs/create-generation/) |
| Prompt length | API 15,000 Unicode code points. Prompt guide 20,000 characters | [S1](https://platform.sand.ai/docs/create-generation/) [S4](https://sand.ai/resource/magi-2-prompt-guide/) |
| Audio output | Optional native audio, on by default | [S1](https://platform.sand.ai/docs/create-generation/) |
| Reference images | 10 images, <30 MB each, 16–10,000 px per side, ≤16 MP, ≤100:1 longest to shortest side | [S2](https://platform.sand.ai/docs/api-reference/) |
| Reference videos | 5 videos, ≤200 MB each, 2–30 s each, ≤30 s total | [S2](https://platform.sand.ai/docs/api-reference/) |
| Reference audio | 5 audio clips, ≤15 MB each, 2–30 s each, ≤30 s total | [S2](https://platform.sand.ai/docs/api-reference/) |
| Shared limits and frames | 20 references plus one text part. Frame mode separate where offered | [S1](https://platform.sand.ai/docs/create-generation/) [S5](https://sandbase.ai/docs/api-reference/magi-2) |

## How references work

The native API preserves part order and accepts typed references. A required tag spelling there is Not documented. In Sand’s Playground, select the uploaded asset with `@`. ComfyUI labels images, footage and audio `@Image1`, `@Video1` and `@Audio1`, starting at one for each type. Bind character or scene to stills, movement to clips, voice or cadence to sound. SandBase’s frame-capable routes take a first and optional last frame instead of free references. Its native-format route lists no frame inputs.

## How to create good references

**Unofficial** — For a timed reveal, shoot a character sheet straight on and in profile. Use one clear face close-up and one full outfit on a grey background under soft light. Turn the product to expose the latch. Match the wide location plate to the lens height and use a separate color study. Export individual high-resolution crops within the pixel cap. Remove any extra clip that cues a second reveal.

## Prompt structure

Sand recommends identifying the subject, placing it in a setting and describing the action. Use a timeline for cuts and sound. Examples use ComfyUI tags.

**Unofficial · original examples**

- **Character consistency** — The porter in @Image1 waits under the station clock from @Image2. Keep the shaved temple as he turns to the whistle. A slow push in.
- **Product shot** — Preserve the lacquer and latch on the trunk from @Image1. Use @Video1 only for the hinge speed. The lid clicks open into a stripe of sunlight.
- **Multi-shot scene** — 0–3 s. Wide platform from @Image1 as a train stops. 3–6 s. Cut to the porter in @Image2 reaching for the latch. 6–8 s. The sound from @Audio1 cues a cut inside the trunk.

## Common failures and fixes

**Unofficial** — When a cue arrives late, trim silence before upload. For rejected text, follow the API cap. Keep both camera speed and playback speed explicit for slow motion.

## Best for / avoid for

**Unofficial**

- **Best for** — Timed reveals with separate movement and sound cues.
- **Avoid for** — Native 4K or assumptions based on the open Preview weights.

## Sources

- [S1 · Sand AI • Create a generation](https://platform.sand.ai/docs/create-generation/)
- [S2 · Sand AI • API and upload limits](https://platform.sand.ai/docs/api-reference/)
- [S3 · Sand AI • Model listing](https://platform.sand.ai/docs/model-pricing/)
- [S4 · Sand AI • MAGI-2 prompt guide](https://sand.ai/resource/magi-2-prompt-guide/)
- [S5 · SandBase • Route comparison and media limits](https://sandbase.ai/docs/api-reference/magi-2)
- [S6 · Sand AI • Separate Preview release](https://sand.ai/blog/magi-2-preview/)
- [S7 · ComfyUI • magi-2](../docs/magi-2/magi-2.md)
- [S8 · ComfyUI • Magi2ReferenceToVideoApi](../docs/magi-2/Magi2ReferenceToVideoApi.md)
- [S9 · ComfyUI • Magi2ImageToVideoApi](../docs/magi-2/Magi2ImageToVideoApi.md)
