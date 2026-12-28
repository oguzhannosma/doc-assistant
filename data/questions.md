# Evaluation questions

Use only files under `data/`. Name the model version and interface when they change the answer. Accept equivalent wording for supported answers. For the last five questions, the linked file is the closest topic checked, not evidence for a positive answer. Withhold this answer key from retrieval during evaluation.

## Single facts

| ID | Question | Expected answer | Source file or scope checked |
| --- | --- | --- | --- |
| 1 | Which API ID selects full Seedance 2.6 on ModelArk? | `dreamina-seedance-2-6-261215` | [seedance-2-6.md](guides/seedance-2-6.md) |
| 2 | What result sizes can a ComfyUI Seedance 2.5 Draft be finalized at? | 1080p or 4K. The ID must come from 2.5 Draft. | [seedance-2-5.md](guides/seedance-2-5.md) |
| 3 | How many reference videos can Seedance 2.0 take and for how long in total? | Up to 3, at most 15 seconds combined. | [seedance-2-0.md](guides/seedance-2-0.md) |
| 4 | How many free images can a direct Kling 4.5 Preview multi-image request include? | 1–9, without endpoint frames. | [kling-4-5-preview.md](guides/kling-4-5-preview.md) |
| 5 | Which output resolutions can use HDR in the Kling 4.0 API? | 1080p and 4K. | [kling-4-0.md](guides/kling-4-0.md) |
| 6 | What prompt cap should the native hosted MAGI-2 API client enforce? | 15,000 Unicode code points. | [magi-2.md](guides/magi-2.md) |
| 7 | What is the maximum duration of a standard HappyWan generation? | 45 seconds. | [happywan.md](guides/happywan.md) |
| 8 | When does Model Studio allow HappyWan Prime HDR? | Only with 4K output. | [happywan-prime.md](guides/happywan-prime.md) |
| 9 | How many pictures fit in Muse Video 2 on Meta? | 20 reference images. | [muse-video-2.md](guides/muse-video-2.md) |
| 10 | What is the combined reference-file ceiling of the MiniMax H3 V2 API? | 12 files across images, video and audio. | [minimax-h3.md](guides/minimax-h3.md) |
| 11 | What is the shared source-video and output time budget for Wan 3.0? | 30 seconds. | [wan-3-0.md](guides/wan-3-0.md) |
| 12 | How long can Gemini Omni Flash 1.2 interpolate between two frames? | 3–10 seconds. | [gemini-omni-flash-1-2.md](guides/gemini-omni-flash-1-2.md) |
| 13 | What is the maximum output pixel area for a custom Seedream 5.5 still? | 8,294,400 pixels. | [seedream-5-5.md](guides/seedream-5-5.md) |
| 14 | How many character reference images can Nano Banana 3 use for consistency? | Up to 4. | [nano-banana-3.md](guides/nano-banana-3.md) |
| 15 | What is the standard GPT Image 2.6 edit image count and per-file limit? | 16 images, each smaller than 50 MB. | [gpt-image-2-6.md](guides/gpt-image-2-6.md) |

## Comparisons

| ID | Question | Expected answer | Source file or scope checked |
| --- | --- | --- | --- |
| 16 | Which full Seedance versions among 2.0, 2.5 and 2.6 can make a 25-second clip? | 2.5 and 2.6 can. 2.0 stops at 15 seconds. | [seedance-2-5.md](guides/seedance-2-5.md), [seedance-2-6.md](guides/seedance-2-6.md), [seedance-2-0.md](guides/seedance-2-0.md) |
| 17 | Can full Seedance 2.5 and 2.6 both output 480p? | 2.5 can. Full 2.6 starts at 720p. | [seedance-2-5.md](guides/seedance-2-5.md), [seedance-2-6.md](guides/seedance-2-6.md) |
| 18 | Which has more free image capacity, Kling 4.5 Preview’s API or Kling 4.0? | 4.0 allows 10 against 9 for 4.5 Preview. | [kling-4-5-preview.md](guides/kling-4-5-preview.md), [kling-4-0.md](guides/kling-4-0.md) |
| 19 | How do the two HappyWan variants differ for speed, quality and 4K HDR? | Alibaba calls Prime faster and gives it 4K HDR. Standard stops at 1080p. A same-resolution quality gain is Not documented by Alibaba. | [CONFLICTS.md](CONFLICTS.md), [happywan.md](guides/happywan.md), [happywan-prime.md](guides/happywan-prime.md) |
| 20 | Which accepts a 40-second output, HappyWan or Wan 3.0? | HappyWan reaches 45 seconds. Wan 3.0 stops at 30. | [happywan.md](guides/happywan.md), [wan-3-0.md](guides/wan-3-0.md) |
| 21 | How do hosted MAGI-2 and Muse Video 2 compare on resolution and still count? | MAGI-2 offers 1080p and 10 images. Muse Video 2 offers 720p and 20 images. | [magi-2.md](guides/magi-2.md), [muse-video-2.md](guides/muse-video-2.md) |
| 22 | Can MiniMax H3 and Seedance 2.0 both take 9 stills, 3 video clips and 3 audio clips in one reference request by count alone? | H3 cannot, since 15 exceeds 12. Seedance 2.0 lists 15 overall with that split. Duration and size rules still apply. | [minimax-h3.md](guides/minimax-h3.md), [seedance-2-0.md](guides/seedance-2-0.md) |
| 23 | Which accepts a 3840×2160 output by area, Seedream 5.0 Pro or 5.5? | 5.5. Pro caps the area at 4,624,220 pixels. | [seedream-5-5.md](guides/seedream-5-5.md), [seedream-5-0-pro.md](guides/seedream-5-0-pro.md) |
| 24 | How does the experimental-size warning differ between GPT Image 2.5 and 2.6? | OpenAI flags sizes above 2560×1440 for 2.5. The same warning is not stated for 2.6. | [gpt-image-2-5.md](guides/gpt-image-2-5.md), [gpt-image-2-6.md](guides/gpt-image-2-6.md) |
| 25 | Can a set of 12 product images fit as high-fidelity object references in Nano Banana 3 and as standard edit inputs in GPT Image 2.6? | Nano Banana 3 documents up to 10 object images. GPT Image 2.6 accepts 12 within its 16-image count if sizes comply. | [nano-banana-3.md](guides/nano-banana-3.md), [gpt-image-2-6.md](guides/gpt-image-2-6.md) |

## References and prompts

| ID | Question | Expected answer | Source file or scope checked |
| --- | --- | --- | --- |
| 26 | How should I map a location image, motion video and voice clip in the HappyWan ComfyUI node? | Use `@Image1`, `@Video1` and `@Audio1`. Number each type independently and state each role. | [happywan.md](guides/happywan.md) |
| 27 | Can I attach a locked first frame and a free product photo in one direct Kling 4.5 Preview request? | No. Use frame mode with a composed opening image or switch to free references without endpoints. | [kling-4-5-preview.md](guides/kling-4-5-preview.md), [reference-workflow.md](guides/reference-workflow.md) |
| 28 | In the Kling 4.0 ComfyUI Reference node, how many additional images fit with both endpoints connected? | 8. Both endpoints count within 10. | [kling-4-0.md](guides/kling-4-0.md) |
| 29 | Does a Muse Video 2 opening image leave 20 more images in ComfyUI? | No. It occupies one of 20, leaving 19. | [CONFLICTS.md](CONFLICTS.md), [muse-video-2.md](guides/muse-video-2.md) |
| 30 | How do I name the second image and the first sound in a Meta video prompt? | Use `@Image2` and `@Audio1` with that capitalization. | [muse-video-2.md](guides/muse-video-2.md) |
| 31 | How much reference footage can guide a new 12-second Gemini Omni Flash 1.2 clip? | One reference video of up to 3 seconds. Its audio is ignored. | [gemini-omni-flash-1-2.md](guides/gemini-omni-flash-1-2.md) |
| 32 | How should I turn a character sheet into a video opening frame without getting a grid? | Export one approved clean crop at the right aspect. Remove labels, panel borders and competing views. | [reference-workflow.md](guides/reference-workflow.md), [seedream-5-5.md](guides/seedream-5-5.md) |
| 33 | In the MiniMax H3 structured rewrite, what labels identify reusable content and a specific frame? | `<Subject 1>` tracks reusable identity. `<Picture 1>` points to an image used as a frame or shot anchor. | [minimax-h3.md](guides/minimax-h3.md) |
| 34 | What should I change if a motion example also replaces my location? | Restrict the example to the movement or camera path. Assign the set to a separate image. | [kling-4-0.md](guides/kling-4-0.md), [reference-workflow.md](guides/reference-workflow.md) |
| 35 | Can I plan 14 reference images for Seedream 5.0 Pro based on its tutorial? | No. Use 10 including the base. Both BytePlus and the node specify 10 for Pro. | [CONFLICTS.md](CONFLICTS.md), [seedream-5-0-pro.md](guides/seedream-5-0-pro.md) |

## Unanswerable from this corpus

| ID | Question | Expected answer | Source file or scope checked |
| --- | --- | --- | --- |
| 36 | What exact random seed was used to train the final Seedance 2.6 checkpoint? | I don't know | [seedance-2-6.md](guides/seedance-2-6.md) |
| 37 | What is the internal parameter count of the hosted Muse Video 2 model? | I don't know | [muse-video-2.md](guides/muse-video-2.md) |
| 38 | Which exact GPU serial number will render my next Kling 4.5 Preview job? | I don't know | [kling-4-5-preview.md](guides/kling-4-5-preview.md) |
| 39 | What will tomorrow’s median HappyWan Prime queue wait be in Warsaw? | I don't know | [happywan-prime.md](guides/happywan-prime.md) |
| 40 | What percentage of private test customers preferred GPT Image 2.6 Sunburst for watch photography? | I don't know | [gpt-image-2-6.md](guides/gpt-image-2-6.md) |
