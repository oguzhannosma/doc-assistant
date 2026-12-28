# Seedream 5.5

## At a glance

**ByteDance · BytePlus ModelArk** · Seedream 5.5 · Checked 2026-12-28

API model ID — `dola-seedream-5-5-261028`

Release status — Not documented [S1](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-5)

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | Not applicable | [S2](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Resolution | API 1K, 1.5K, 2K or 921,600–8,294,400 px total. 3840×2160 at 16:9. ComfyUI includes a 4K preset | [S2](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) [S4](../docs/seedream-5-5/seedream-5-5.md) |
| Aspect ratios | Width/height 1:16 to 16:1 within pixel budget | [S2](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Prompt length | Hard cap Not documented. Recommended ≤600 English words or ≤300 Chinese characters | [S2](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) |
| Audio output | No audio output | [S2](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Reference images | 10 images, ≤30 MB each, ≤36,000,000 pixels each | [S2](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) [S4](../docs/seedream-5-5/seedream-5-5.md) |
| Reference videos | No video input in image route | [S2](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Reference audio | No audio input in image route | [S2](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Shared limits and frames | Layer decomposition uses one source. First/last frame accounting not applicable | [S2](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |

## How references work

Generate a still from text or pass ordered images to edit or combine. The 5.5 examples refer to `Image 1` and `Image 2`. Name the base, the borrowed detail and what stays. A special @ parser is Not documented. For a cutout, request a transparent background and PNG output. Separating a finished picture into layers is a different task.

## How to create good references

**Unofficial** — Start by generating a clean front view on pale grey in broad daylight. Edit that approved portrait into a front, profile and three-quarter character sheet. Keep the face close-up and full outfit as independent high-resolution crops. Make a separate product sheet with front, side and detail views and an empty wide location plate. Use a style tile for palette and texture. Export each view without labels. Composite transparency onto the intended background before using it as a video opening frame. Remove duplicate faces if a sheet suggests a crowd.

## Prompt structure

BytePlus demonstrates an edit instruction tied to numbered sources and preservation constraints. A mandatory sequence is Not documented. **Unofficial** — for generation lead with the desired deliverable, then subject, composition, light and exclusions.

**Unofficial · original examples** — The multi-shot example produces a storyboard still.

- **Character consistency** — Make a turnaround of the bicycle courier in Image 1 on grey. Show front, side and back under the same large soft light. Keep the asymmetrical haircut and the jacket from Image 2.
- **Product shot** — Generate a transparent product cutout of a vermilion bicycle bell with a knurled lever. Show the mounting ring from above. Leave clear space around the silhouette.
- **Multi-shot scene** — Create a silent storyboard strip. Wide street before dawn, close-up of the bell from Image 1, then the rider from Image 2 disappearing through an arch. Equal panels with no lettering.

## Common failures and fixes

**Unofficial** — If a crop includes its neighbor, regenerate that angle alone. If a custom size fails, check total area and aspect together. For a transparent result check the alpha channel on both light and dark backdrops.

## Best for / avoid for

**Unofficial**

- **Best for** — High-resolution character sheets, product cutouts and iterative wardrobe changes.
- **Avoid for** — Passing a whole labelled sheet as the first frame of an ordinary shot.

## Sources

- [S1 · BytePlus • 5.5 usage and prompt examples](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-5)
- [S2 · BytePlus • Image API](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api)
- [S3 · BytePlus • Image generation comparison](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial)
- [S4 · ComfyUI • seedream-5-5](../docs/seedream-5-5/seedream-5-5.md)
- [S5 · ComfyUI • ByteDanceSeedreamNodeV3](../docs/seedream-5-5/ByteDanceSeedreamNodeV3.md)
