# Seedream 5.0 Pro

## At a glance

**ByteDance · BytePlus ModelArk** · Seedream 5.0 Pro · Checked 2026-12-28

API model ID — `dola-seedream-5-0-pro-260628`

Release status — Not documented [S1](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-0-pro)

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | Not applicable | [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S4](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Resolution | 1K, 1.5K, 2K or custom 921,600–4,624,220 px total | [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S4](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Aspect ratios | Width/height 1:16 to 16:1 within pixel budget | [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S4](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Prompt length | Hard cap Not documented. Recommended ≤600 English words or ≤300 Chinese characters | [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) |
| Audio output | No audio output | [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S4](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Reference images | 10 images, ≤30 MB each, ≤36,000,000 pixels each | [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S4](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) [S6](../docs/seedream-5-5/ByteDanceSeedreamNodeV3.md) |
| Reference videos | No video input in image route | [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S4](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Reference audio | No audio input in image route | [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S4](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |
| Shared limits and frames | Layer decomposition uses one source. First/last frame accounting not applicable | [S3](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) [S4](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial) |

## How references work

Text alone creates a new picture. For editing supply a base and reference images and distinguish `Image 1` from `Image 2` in input order. The editing guide also shows point and box targeting for local changes. A required @ tag is Not documented. Name the parts that should not move. In ComfyUI a batch counts by picture. The 14-image statement in the tutorial conflicts with the API and node. See [conflicts](../CONFLICTS.md).

## How to create good references

**Unofficial** — Generate a full-length neutral pose first, then edit it into a front, side and rear character sheet. Keep camera height, plain backdrop and soft shadows fixed. Export the face close-up and outfit separately at a size large enough to see the hem. Photograph the product straight on and from the handling angle. For video, export an empty location plate matching the intended crop and keep a separate texture tile. Remove any extra view that differs in fabric or proportions.

## Prompt structure

The editing guide specifies a target region, an operation and a replacement source. A universal order for generation is Not documented. **Unofficial** — describe the sheet layout first and name fixed traits last.

**Unofficial · original examples** — The multi-shot example produces a storyboard still.

- **Character consistency** — Generate a wardrobe sheet for a glassblower in a charcoal apron. Front and side on a cream sweep, even light, a triangular patch on the left pocket in both views.
- **Product shot** — Edit the bottle in Image 1. Replace only the stopper with the cork from Image 2. Keep the shoulder curve, camera angle and caustics on the counter.
- **Multi-shot scene** — Lay out three storyboard panels for the artisan from Image 1. Establish the workshop, isolate a turning rod, finish with the bottle from Image 2 on a shelf. Maintain screen direction.

## Common failures and fixes

**Unofficial** — If the accessory moves between sides, reference the same front view for each edit. If a multi-image request fails, count the base and every batch member. Store each approved panel separately for a video model.

## Best for / avoid for

**Unofficial**

- **Best for** — Region-specific still edits and matching a product across storyboard panels.
- **Avoid for** — Assuming the 5.5 output area or the Lite reference allowance.

## Sources

- [S1 · BytePlus • 5.0 Pro tutorial](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-0-pro)
- [S2 · BytePlus • 5.0 Pro editing prompts](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-0-pro-editing-guide)
- [S3 · BytePlus • Image API](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api)
- [S4 · BytePlus • Image generation comparison](https://docs.byteplus.com/en/docs/ModelArk/image-generation-tutorial)
- [S5 · ComfyUI • seedream-5-pro](../docs/seedream-5-0-pro/seedream-5-pro.md)
- [S6 · ComfyUI • ByteDanceSeedreamNodeV3](../docs/seedream-5-5/ByteDanceSeedreamNodeV3.md)
