# MiniMax H3

## At a glance

**MiniMax** · MiniMax H3 · Checked 2026-12-28

API model ID — `MiniMax-H3`

Release status — Not documented [S1](https://platform.minimax.io/docs/api-reference/video-generation-v2-create)

The hosted V2 endpoint is the scope here. See [version differences](../CONFLICTS.md).

## Limits

Values describe the named provider route unless a platform is identified. Counts and file sizes are maxima unless stated otherwise.

| Field | Limit | Evidence |
| --- | --- | --- |
| Duration | 4–15 s via API. ComfyUI tutorial 5–15 s | [S1](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) [S4](../docs/minimax-h3/minimax-h3.md) |
| Resolution | 480P via RunningHub, 768P, 2K | [S1](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) |
| Aspect ratios | Adaptive, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16. Text needs a fixed ratio, frame mode adapts | [S1](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) |
| Prompt length | Not documented | [S1](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) |
| Audio output | Optional native audio | [S1](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) [S4](../docs/minimax-h3/minimax-h3.md) |
| Reference images | 9 images, ≤30 MB each, 256–5760 px per side | [S1](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) |
| Reference videos | 3 videos, ≤50 MB each, 2–15 s each, ≤15 s total | [S1](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) |
| Reference audio | 3 audio clips, ≤15 MB each, 2–15 s each, ≤15 s total | [S1](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) |
| Shared limits and frames | 12 references across types. Body ≤64 MB. First, last or both exclude reference inputs | [S1](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) |

## How references work

The API assigns media roles in `content`. ComfyUI’s hosted examples refer to `Image 1`, `Video 1`, `Audio 1` in order by type. The provider’s structured rewrite guide uses `<Subject 1>` for reusable identity, `<Picture 1>` for a frame, `<Video 1>` for source timing and `<Audio 1>` for sound. Maintain each definition across shots. A required API tag parser is Not documented. Local MiniMaxH3ReferenceToVideo builds conditioning and has its own slots.

## How to create good references

**Unofficial** — Begin with a simple turnaround, a face close-up showing the lips and a full outfit on a plain background. Match lighting and eye level. Use a side product shot for hand contact and a wide location plate for blocking. Keep style swatches free of extra people. Export crisp stills near delivery size. Trim clips to the useful gesture. Remove redundant references before combining media types.

## Prompt structure

For a full rewrite, define the subjects, summarize the goal, explain what transfers, sequence the pictures and dialogue, then separate scene sound from score direction. These abbreviated briefs use the hosted ComfyUI naming convention.

**Unofficial · original examples**

- **Character consistency** — Image 1 defines the conductor, Audio 1 her voice. Keep her short curls. She lifts a baton and whispers “Ready?” Tight framing, quiet hall, no score.
- **Product shot** — Image 1 fixes the shape of the baton case. Video 1 gives only the opening motion. A thumb slides the latch. Hold on the red lining. Close, dry click.
- **Multi-shot scene** — Image 1 defines the conductor and Image 2 the pit. Wide as she steps up. Cut to her eyes. Cut to a raised hand. Keep the sleeve unchanged. Seats creak, then silence.

## Common failures and fixes

**Unofficial** — When a combined request fails, count all files before checking the per-type totals. For swapped dialogue, bind one speaker ID to each voice throughout. Do not apply Max prompt limits to base H3.

## Best for / avoid for

**Unofficial**

- **Best for** — Short performance beats with detailed sound and speech direction.
- **Avoid for** — Long uninterrupted shots or a request mixing boundary frames and free references.

## Sources

- [S1 · MiniMax • Video V2 create task](https://platform.minimax.io/docs/api-reference/video-generation-v2-create)
- [S2 · MiniMax • Full reference prompting](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md)
- [S3 · MiniMax • Frame and text prompting](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md)
- [S4 · ComfyUI • minimax-h3](../docs/minimax-h3/minimax-h3.md)
- [S5 · ComfyUI • minimax-h3-prompt-guide](../docs/minimax-h3/minimax-h3-prompt-guide.md)
- [S6 · ComfyUI • MiniMaxH3ReferenceToVideo](../docs/minimax-h3/MiniMaxH3ReferenceToVideo.md)
