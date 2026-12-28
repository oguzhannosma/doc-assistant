# GPT Image 2.5

## At a glance

**OpenAI** · GPT Image 2.5 · Checked 2026-12-28

API model ID — `gpt-image-2.5-flare` / `gpt-image-2.5-sunburst`

Release status — Not documented [S1](https://developers.openai.com/api/docs/guides/image-generation)

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | Not applicable | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) |
| Resolution | Auto or custom. Each edge multiple of 16, ≤3840 px. Area 655,360–8,294,400 px. Above 2560×1440 experimental | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) |
| Aspect ratios | 1:3 to 3:1 | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) |
| Prompt length | 32,000 characters for generation and editing | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) [S4](https://developers.openai.com/api/reference/python/resources/images/methods/edit) |
| Audio output | No audio output | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) |
| Reference images | 16 per standard edit, <50 MB each, PNG, JPEG or WebP | [S4](https://developers.openai.com/api/reference/python/resources/images/methods/edit) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) |
| Reference videos | No video input on Images routes | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) |
| Reference audio | No audio input on Images routes | [S2](https://developers.openai.com/api/reference/resources/images/methods/generate) [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) |
| Shared limits and frames | Base included in 16. First/last frame slots not applicable | [S3](https://developers.openai.com/api/reference/resources/images/methods/edit) [S4](https://developers.openai.com/api/reference/python/resources/images/methods/edit) |

## How references work

Generate from text or pass ordered images for edits. Say which is the base, what to take from image 2 and where it belongs. A special @ token is Not documented. Mask or markup targets the first image. Additional inputs serve as visual references. These are still-image operations. Keep the chosen 2.5 variant explicit when comparing revisions.

## How to create good references

**Unofficial** — Make a character sheet by editing an approved frontal portrait into eye-level profile and three-quarter views. Keep one soft key and neutral backdrop. Export the face close-up and full outfit as separate files. Match a product front view to a second angle that reveals its thickness. Build a wide location plate and a separate style sample. Crop away all panel borders and match the video frame. Start within the nonexperimental area. Remove competing wardrobe variants when an accessory changes sides.

## Prompt structure

OpenAI recommends naming the intended deliverable first, then subject, composition, style and constraints. For edits identify the change and the features to preserve. Refine one issue per pass.

**Unofficial · original examples** — The multi-shot example produces a storyboard still.

- **Character consistency** — Studio reference sheet for the violin repairer in image 1. Match the work shirt from image 2. Show the front and right profile with equal head size. Preserve the white forelock.
- **Product shot** — Edit image 1. Replace only the worn case handle with the handle in image 2. Match the screw spacing, perspective and cast shadow. Retain the scratched leather.
- **Multi-shot scene** — Create three reference stills as a storyboard strip. Wide workshop from image 1, close-up of a slipping peg, reaction of the repairer from image 2. Warm window light from the left throughout.

## Common failures and fixes

**Unofficial** — If the base composition changes, identify it first and specify one local edit. When a large image loses important detail, test a smaller crop and verify the subject again before animation.

## Best for / avoid for

**Unofficial**

- **Best for** — Maintaining an existing 2.5 storyboard and making local corrections.
- **Avoid for** — A job that requires guaranteed performance above the documented experimental threshold.

## Sources

- [S1 · OpenAI • Image guide](https://developers.openai.com/api/docs/guides/image-generation)
- [S2 · OpenAI • Generate API](https://developers.openai.com/api/reference/resources/images/methods/generate)
- [S3 · OpenAI • Edit API](https://developers.openai.com/api/reference/resources/images/methods/edit)
- [S4 · OpenAI • Edit file requirements](https://developers.openai.com/api/reference/python/resources/images/methods/edit)
- [S5 · OpenAI • 2.5 Flare model](https://developers.openai.com/api/docs/models/gpt-image-2.5-flare)
- [S6 · OpenAI • Image prompting, 2.5 selection](https://developers.openai.com/api/docs/guides/image-prompting?model=gpt-image-2.5)
- [S7 · ComfyUI • gpt-image-2-5](../docs/gpt-image-2-5/gpt-image-2-5.md)
- [S8 · ComfyUI • OpenAIGPTImageNodeV3](../docs/gpt-image-2-6/OpenAIGPTImageNodeV3.md)
