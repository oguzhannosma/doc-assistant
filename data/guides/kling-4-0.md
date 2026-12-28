# Kling 4.0

## At a glance

**Kuaishou · Kling AI** · Kling 4.0 · Checked 2026-12-28

API model ID — `kling-4.0` (Omni route suffix)

Release status — Not documented [S1](https://kling.ai/document-api/api/video/4-0)

The API route selects full 4.0. A separate model field is Not documented. Flash is a separate route. See [HDR and interface notes](../CONFLICTS.md).

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 3–30 s | [S2](https://kling.ai/document-api/api/usage-guide/kling-4-0) [S6](../docs/kling-4-0/Kling4ReferenceToVideoNode.md) |
| Resolution | 720p SDR, 1080p or 4K in SDR or HDR | [S1](https://kling.ai/document-api/api/video/4-0) [S6](../docs/kling-4-0/Kling4ReferenceToVideoNode.md) |
| Aspect ratios | Adaptive, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16 | [S1](https://kling.ai/document-api/api/video/4-0) [S6](../docs/kling-4-0/Kling4ReferenceToVideoNode.md) |
| Prompt length | ≤26,000 English or ≤11,000 non-English characters. Mixed E/26000 + N/11000 ≤ 1 | [S1](https://kling.ai/document-api/api/video/4-0) |
| Audio output | Generated sound and speech | [S4](https://kling.ai/quickstart/kling-4-model-user-guide) [S6](../docs/kling-4-0/Kling4ReferenceToVideoNode.md) |
| Reference images | 10 images, ≤30 MB each | [S4](https://kling.ai/quickstart/kling-4-model-user-guide) [S1](https://kling.ai/document-api/api/video/4-0) |
| Reference videos | 5 videos, ≤300 MB each, 3–30 s each, ≤30 s total | [S4](https://kling.ai/quickstart/kling-4-model-user-guide) |
| Reference audio | Voice profiles only. 3 profiles, source audio 5–30 s, ≤50 MB per file | [S4](https://kling.ai/quickstart/kling-4-model-user-guide) [S2](https://kling.ai/document-api/api/usage-guide/kling-4-0) |
| Shared limits and frames | 15 Omni assets total including elements and profiles. Separate keyframe mode ≤10 frames | [S4](https://kling.ai/quickstart/kling-4-model-user-guide) [S2](https://kling.ai/document-api/api/usage-guide/kling-4-0) [S7](../docs/kling-4-0/Kling4ImageToVideoNode.md) |

## How references work

In the API give each asset a distinct ID and reference it as `@image_1` or `@video_1` if those are the names you assign. Use images for identity or setting, clips for movement, and profiles for speech. When the Omni route combines anchors and references, put the opening image first and the closing image last. They share the ten-image allowance. ComfyUI numbers `@Image1` and `@Video1` independently in connection order. Its Reference node counts start and end inside ten images. Its Image node numbers the opening, intervening frames and ending chronologically.

## How to create good references

**Unofficial** — Draw a matched-scale turnaround and export a frontal face close-up and profile in a plain studio. Keep side lighting and outfit seams consistent. Add a three-quarter product view with a visible grip, a wide location plate and a separate palette reference. Render keyframes at one aspect and output resolution. Duplicate poses can create unwanted pauses. Keep only the frames that change trajectory.

## Prompt structure

Kling’s API guide maps assets to roles, sets the scene and treatment, describes events in order, then specifies speech and other sounds. These examples use chosen IDs.

**Unofficial · original examples**

- **Character consistency** — @portrait fixes the chef’s features. @apron fixes the knot and stripes. In a bright galley she glances up, then back at the dough. Match the slow arc in @move. Quiet hull creaks.
- **Product shot** — @knife determines the handle and blade shape. @stone sets the surface. Track the bevel as a droplet rolls to the tip. Preserve the cutout in the handle.
- **Multi-shot scene** — Use @chef for identity and @galley for layout. Start wide as the boat pitches. Cut close to a bowl sliding left. A hand catches it. The chef says “Steady.”

## Common failures and fixes

**Unofficial** — If a tenth reference fails, subtract connected endpoints. If a clip transfers unwanted scenery, restrict it to movement. For arbitrary sound effects describe the sound or add it afterwards.

## Best for / avoid for

**Unofficial**

- **Best for** — Choreography with several poses, a motion example or voice profiles.
- **Avoid for** — Using a prerecorded effects track as a general audio reference.

## Sources

- [S1 · Kling • 4.0 API](https://kling.ai/document-api/api/video/4-0)
- [S2 · Kling • 4.0 API usage](https://kling.ai/document-api/api/usage-guide/kling-4-0)
- [S3 · Kling • 4.0 prompt guide](https://kling.ai/document-api/api/usage-guide/kling-4-0-prompt-guide)
- [S4 · Kling • 4.0 user guide](https://kling.ai/quickstart/kling-4-model-user-guide)
- [S5 · ComfyUI • kling-4-0](../docs/kling-4-0/kling-4-0.md)
- [S6 · ComfyUI • Kling4ReferenceToVideoNode](../docs/kling-4-0/Kling4ReferenceToVideoNode.md)
- [S7 · ComfyUI • Kling4ImageToVideoNode](../docs/kling-4-0/Kling4ImageToVideoNode.md)
