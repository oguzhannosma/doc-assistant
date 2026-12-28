# Conflicting limits and platform differences

Checked 2026-12-28. Use the exact provider route for API requests and the named node for wiring ComfyUI. For a request passing through both layers, stay within both documented constraints. A platform feature may have a different implementation. No generation request was made to test behavior.

## HappyWan Prime — speed, quality and 4K HDR

- [Alibaba’s Prime model card](https://www.alibabacloud.com/help/en/model-studio/happywan-prime) identifies the faster version. The [Model Studio API](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) adds 4K to Prime and permits HDR only at 4K. Standard stops at 1080p.
- [Cloudflare’s listing](https://developers.cloudflare.com/ai/models/alibaba/happywan-prime/) calls Prime the higher-quality tier and lists 480p, 720p and 1080p for its text route. The [ComfyUI tutorial](docs/happywan/happywan.md) describes matching capabilities through 1080p, while the [reference node](docs/happywan/HappyWanReferenceToVideoApi.md) lists Prime 4K and 4K HDR and requires SDR reference video.
- **Decision** — Trust Alibaba for its endpoint. Faster and 4K HDR-capable are supported. A quality improvement at equal settings is Not documented by Alibaba. Higher output resolution alone cannot establish that claim. Check the reseller separately.

## Muse Video 2 — 10 or 20 images

- [Meta’s model catalog](https://dev.meta.ai/docs/models) assigns **10** to Muse Image 2 and **20** to Muse Video 2. The [video guide](https://dev.meta.ai/docs/muse-video) and [request schema](https://dev.meta.ai/docs/api-reference/videos/schemas) support 20. The [ComfyUI tutorial](docs/muse-video-2/muse-video-2.md) includes the starting image in the 20.
- [VidLab’s third-party listing](https://docs.vidlab.ai/models/muse-video-2) uses 10 reference attachments as a standard pricing threshold and describes a higher tier through 20. A provider hard limit of 10 for this video model was not found.
- **Decision** — Use 20 for Meta Video. A starting still plus 19 other images fills the ComfyUI budget. Treat pricing, still-image generation and video input separately.
- **Video file sizes** — ComfyUI gives 50 MB per clip. Meta’s schema distinguishes 50 MiB by URL from 192 MiB by file ID and 640 MiB of video combined. Keep the units and delivery path with the answer.

## Kling 4.5 Preview — reference images or endpoints

- The [image API](https://kling.ai/document-api/api/video/4-5-preview/image-to-video) supports **1–9** free images with named IDs **or** a first frame plus an optional last. It excludes a last frame by itself. [Kling’s workspace overview](https://kling.ai/feature/kling-4-5-preview) describes Keyframes with no Omni mode. These interfaces differ.
- The [ComfyUI image node](docs/kling-4-5-preview/Kling45ImageToVideoNode.md) lists first, last or both, with no free image slots. The [tutorial](docs/kling-4-5-preview/kling-4-5-preview.md) describes first or first plus last. [Text to Video](docs/kling-4-5-preview/Kling45TextToVideoNode.md) has no image input.
- **Decision** — Follow the API schema for direct calls. Do not mix the two modes or assume last-only works upstream. Last-only is documented at node level and was not run. The same tutorial’s 16,000 tokens and the API’s 52,000 English or 22,000 non-English characters are different measures. Use the API’s weighted character rule on that route.

## Other differences that affect requests

| Scope | Sources and competing values | Decision |
| --- | --- | --- |
| Seedance media minimum | [ComfyUI node](docs/seedance-2-5/ByteDance2ReferenceNodeV2.md) accepts 1.8 s. [BytePlus video API](https://docs.byteplus.com/en/docs/ModelArk/create-video-generation-task-api) specifies 2 s for ordinary reference clips. | Use at least 2 s. The upstream requirement is stricter. Editing has separate rules. |
| Seedance output tiers | [BytePlus model list](https://docs.byteplus.com/en/docs/ModelArk/model-list) starts full 2.6 at 720p and 2.5 at 480p. [2.5 Draft](docs/seedance-2-5/seedance-2-5-draft.md) uses 480p for the preview. | Match the exact model ID. A 2.5 Draft task is distinct from full 2.6 and Flash. |
| Seedream 5.0 Pro | [ComfyUI tutorial](docs/seedream-5-0-pro/seedream-5-pro.md) advertises 14 images. [The node](docs/seedream-5-5/ByteDanceSeedreamNodeV3.md) gives Pro 10 and Lite 14. [BytePlus API](https://docs.byteplus.com/en/docs/ModelArk/image-generation-api) gives Pro 10. | Use 10 including the base. The API and version-specific node agree. |
| Seedream 5.5 | [ComfyUI](docs/seedream-5-5/seedream-5-5.md) offers a 4K preset. [BytePlus](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-5) lists tiers through 2K and explicit dimensions up to 8,294,400 pixels. | For 4K UHD use 3840×2160 on the API. A UI label need not be a valid API tier. |
| Kling 4.0 HDR | [User guide](https://kling.ai/quickstart/kling-4-model-user-guide) describes HDR as forthcoming in its overview. [API settings](https://kling.ai/document-api/api/video/4-0) and [ComfyUI](docs/kling-4-0/Kling4ReferenceToVideoNode.md) offer 1080p HDR and 4K HDR. | Follow the explicit settings for these routes. 720p stays SDR. |
| MAGI-2 text | [Sand AI prompt guide](https://sand.ai/resource/magi-2-prompt-guide/) says 20,000 characters. [Sand AI API](https://platform.sand.ai/docs/create-generation/) limits text to 15,000 Unicode code points. [SandBase](https://sandbase.ai/docs/api-reference/magi-2) and [ComfyUI](docs/magi-2/Magi2ReferenceToVideoApi.md) also give 15,000. | Use the binding API limit of 15,000. Do not use the [open Preview](https://sand.ai/blog/magi-2-preview/) to fill gaps. |
| MAGI-2 image size | [Sand AI upload rules](https://platform.sand.ai/docs/api-reference/) specify 16–10,000 px per side and ≤16,000,000 pixels. [SandBase](https://sandbase.ai/docs/api-reference/magi-2) states ≤16,384 px per side and ≤67,108,864 pixels. | Use native limits for Sand AI and the smaller intersection for portability. |
| MiniMax H3 | [MiniMax V2](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) gives 4–15 s for base H3 at 480P, 768P or 2K. [Hosted tutorial](docs/minimax-h3/minimax-h3.md) describes 5–15 s and a 2K example. [Local conditioning](docs/minimax-h3/MiniMaxH3ReferenceToVideo.md) is a separate workflow. | Use V2 for base API calls. Keep the tutorial’s minimum on that workflow. Max has a different minimum. |
| Gemini Omni Flash 1.2 | [ComfyUI tutorial](docs/gemini-omni-flash-1-2/gemini-omni-flash-1-2.md) describes 14 images and 3 videos up to 15 s each. [Node](docs/gemini-omni-flash-1-2/GeminiVideoOmniV2.md) exposes 14 slots for images. [Google](https://ai.google.dev/gemini-api/docs/omni) allows 6 reference pictures and 3-second reference clips, up to 3 for 3–10 s outputs or 1 for 11–15 s. | For Google use its duration-dependent cap. An edit source may be 15 s. A reference clip has a different role. |
