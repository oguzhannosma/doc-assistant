# GPT Image 2.6

## At a glance

**OpenAI** · GPT Image 2.6 · Checked 2026-12-28

API model ID — `gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`

Release status — Not documented [S1](https://developers.openai.com/api/docs/guides/image-generation)

Scope is still output from the Images API. See the [editing guide](https://developers.openai.com/api/docs/guides/image-generation) for stored and follow-up edits.

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | Not applicable | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) |
| Resolution | Auto or custom. Each edge multiple of 16, ≤3840 px. Area 655,360–8,294,400 px | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) |
| Aspect ratios | 1:3 to 3:1 | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) |
| Prompt length | 32,000 characters for generation and editing | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) [S4](https://developers.openai.com/api/reference/python/resources/images/methods/edit) |
| Audio output | No audio output | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) |
| Reference images | 16 per standard edit, <50 MB each, PNG, JPEG or WebP | [S4](https://developers.openai.com/api/reference/python/resources/images/methods/edit) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) |
| Reference videos | No video input on Images routes | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) |
| Reference audio | No audio input on Images routes | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) |
| Shared limits and frames | Base included in 16. First/last frame slots not applicable | [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) [S4](https://developers.openai.com/api/reference/python/resources/images/methods/edit) |

## How references work

Use generation for new art and edits for supplied images. Treat image 1 as the base and refer to subsequent sources by position and role in prose. A mandatory tag syntax is Not documented. A transparent markup PNG can point to a region on the first input. Match its oriented dimensions and use either markup or a mask. Flare prioritizes iteration and Sunburst fine detail.

## How to create good references

**Unofficial** — Generate a clean full-length front view in neutral studio light on a plain wall. Edit the approved image into a side and rear character sheet. Inspect the face close-up, hair part and outfit fasteners separately. Make a product view with labels facing camera and a second view showing depth. Create a location plate with the intended lens height and a separate palette swatch. Crop each panel at video resolution without headings or dividers. Remove similar portraits if the output starts blending faces.

## Prompt structure

OpenAI recommends naming the intended deliverable first, then subject, composition, style and constraints. For edits identify the change and the features to preserve. Refine one issue per pass.

**Unofficial · original examples** — The multi-shot example produces a storyboard still.

- **Character consistency** — Character sheet for an overnight baker. Use image 1 for her face and image 2 for the striped apron. Front and profile at equal scale, warm grey sweep, diffuse light. Preserve the eyebrow notch.
- **Product shot** — Edit the countertop in image 1. Place the tin from image 2 inside the marked footprint. Match the window reflection. Preserve the lettering and leave the tiles untouched.
- **Multi-shot scene** — Storyboard for a bakery opening. Wide doorway, close-up of flour on a sleeve, then an overhead tray. Reuse the baker in image 1 and the tiles in image 2. Three distinct panels with no text.

## Common failures and fixes

**Unofficial** — If a markup stroke appears in the art, check that it is on a separate transparent layer. If lettering changes, compare it against the original before handing off to video. Recheck both edge and area constraints after resizing.

## Best for / avoid for

**Unofficial**

- **Best for** — Rapidly testing compositions in Flare and refining details in Sunburst.
- **Avoid for** — Treating a generated label as approved artwork without inspection.

## Sources

- [S1 · OpenAI • Image guide](https://developers.openai.com/api/docs/guides/image-generation)
- [S2 · OpenAI • Generate API](https://developers.openai.com/api/reference/resources/images/methods/generate)
- [S3 · OpenAI • Edit API](https://developers.openai.com/api/reference/resources/images/methods/edit)
- [S4 · OpenAI • Edit file requirements](https://developers.openai.com/api/reference/python/resources/images/methods/edit)
- [S5 · OpenAI • 2.6 Flare model](https://developers.openai.com/api/docs/models/gpt-image-2.6-flare)
- [S6 · OpenAI • Image prompting, 2.6 selection](https://developers.openai.com/api/docs/guides/image-prompting?model=gpt-image-2.6)
- [S7 · ComfyUI • gpt-image-2-6](../docs/gpt-image-2-6/gpt-image-2-6.md)
- [S8 · ComfyUI • OpenAIGPTImageNodeV3](../docs/gpt-image-2-6/OpenAIGPTImageNodeV3.md)
