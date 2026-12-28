# From idea to reference images to a checked video prompt

**Unofficial** — This is a repeatable production exercise. It does not require a generation call. Use assets you own or have permission to use. Check model and platform limits separately in the [comparison](model-comparison.md).

## 1. Turn the idea into a shot brief

A repairer catches a sliding radio on the night ferry. The audience must see the red dial, recognize the repairer and hear the latch click. The deliverable is a short landscape insert. Decide which details cannot change and which can vary. Here the radio, jacket and left-to-right slide are fixed. The rain pattern can change.

Choose the strongest constraint first. If the editor needs an exact match cut, draw the opening or ending frame. If the gesture matters most, choose a model with video references. If an exact recording must play in the edit, retain the original audio track for post-production.

## 2. Create and approve the reference images

Start with a still model such as [GPT Image 2.6](gpt-image-2-6.md) or [Seedream 5.5](seedream-5-5.md). Approve one source image before asking for other angles. An example first prompt follows.

> Create a casting reference for an adult ferry repairer with a short curly fringe, a yellow wax jacket and a dark corduroy collar. Full figure, level camera, soft light from the left, plain warm-grey wall. Empty hands, unobstructed cuffs, natural stance. No lettering.

Then edit that approved image.

> Keep the same face, build and jacket. Arrange a frontal portrait, a right profile and a full rear view on a neutral sheet. Keep the hairline, collar height and seam placement consistent. Leave clear gaps between views.

Keep the full sheet for human review. Export one clean view per file for the video model unless it explicitly expects a storyboard. A labelled grid can be mistaken for an opening composition.

| Asset | What to keep | What to exclude |
| --- | --- | --- |
| Face and outfit | Sharp eyes, readable collar, same light and hair part | Second person, alternate costume |
| Product | Front dial, three-quarter angle, visible latch and a clear scale cue | Hands obscuring the catch |
| Location | Empty cabin, level horizon, bench at the right height | A competing radio or actor |
| Style sample | Reflections and the cool night palette | Faces, logos and unrelated staging |
| Motion clip | Start of slide through hand contact | Lead-in, jump cuts and unwanted camera shake |
| Audio | A clean owned latch recording if the route accepts sound | Silence before the cue or another speaker |

Use the intended frame aspect and enough detail to inspect seams and markings. Check actual dimensions and file size after export. Avoid resizing the same picture repeatedly.

## 3. Map each input and write the video prompt

For this take use [HappyWan](happywan.md) in reference mode. Attach the repairer, the radio and the cabin as images in that order. Attach the sliding motion as the first video. The stills determine appearance and layout. The clip supplies direction and timing only.

> Image 1 sets the repairer’s face and yellow jacket. Image 2 sets the radio’s red dial and metal latch. Use the cabin layout from Image 3. Copy only the left-to-right slide from Video 1. In one low, steady shot the ferry rolls. The radio slips across the bench. Her hand catches the handle before the edge. Hold on the dial as the latch clicks. Rain stays faint under the click.

In ComfyUI translate these labels to `@Image1`, `@Image2`, `@Image3` and `@Video1`. Rebuild the map if you remove a file. For [Kling 4.5 Preview](kling-4-5-preview.md) in frame mode, first compose the repairer and radio into a single opening still, omit the motion clip and describe the slide in words.

## 4. Check the take

Before submission check duration, output size, aspect, endpoint mode, upload order and the actual encoded file sizes. Count each medium separately and then apply any combined cap. Inspect the opening, the frame before hand contact, the contact itself and the final hold. Check the face and collar, direction of travel, hand contact, radio silhouette, lettering and sound timing. Compare adjacent shots at the cut.

## 5. Fix one issue per revision

- **Face changes on the turn** — Replace a distant portrait with the closest matching profile.
- **The radio becomes a different prop** — Remove competing props from the location plate and retain the clearest product view.
- **Camera copies the demonstration** — Limit the example to the sliding gesture and request a fixed camera.
- **Action is rushed** — Cut the establishing beat or divide at hand contact. Recheck duration limits.
- **A collage appears** — Supply a single crop or a finished opening still.
- **Sound lands early** — Trim leading silence and place the click explicitly at contact. Use the original recording in the final edit when exact sync matters.

Keep the approved inputs, their order, interface, model ID, prompt and observed failure together. Reuse that record for the next shot.
