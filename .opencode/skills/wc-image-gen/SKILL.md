---
name: wc-image-gen
description: Generate White Crane images via the local White Crane Generation inference server (MOSS default T2I, Z-Image Turbo optional T2I, Ideogram 4.6 I2I, prompt expansion). Use when brief needs hero images, posters, or visual assets.
---

# WC Image Gen

Inference API: `http://192.168.1.202:8100` — docs at `http://192.168.1.202:8100/docs`.
There is no local server in this repo; all generation goes through the API.

Engine: **White Crane Generation** — MOSS-Image-SFT (MLX 8-bit + 4-step LoRA) as
the default text-to-image model, Z-Image Turbo as the optional internal
text-to-image model, and Ideogram 4.6 (4-step) for image-to-image editing.
Short MOSS prompts are automatically expanded (prompt expansion, PE); detailed
prompts are used as written. Max output is 1920x1088 / 1088x1920 (no 4K).

Prompt library: `.opencode/vendor/open-design/prompt-templates/image/` (93 prompts with model, ratio, attribution).

Flow:
1. `GET /health` — expect `{"status":"ok","models":{"moss_sft_4step":true,"z_image_turbo":false,"ideogram_4_6_q4":true}}`.
2. `POST /generate` (sync) or `POST /submit` (queue). Request body:
```json
{"prompt": "...", "model": "moss", "image_size": "square_hd", "num_images": 1, "output_format": "png", "sync_mode": false}
```
Models: `moss` (default T2I), `zimage` (optional T2I, internal only — not
exposed in Discord), `ideogram` (I2I edit, requires `"references": ["data:image/...;base64,..."]`, 1-3 images).
Refer to references in the prompt as `<Picture 1>`, `<Picture 2>`, ...
Sizes: square_hd / square 1024x1024, portrait_4_3 896x1152, portrait_16_9 768x1344,
landscape_4_3 1152x896, landscape_16_9 1344x768, portrait_1080p 1088x1920,
landscape_1080p 1920x1088, or custom {width,height} 256-1920 (multiples of 32,
max 1920x1088 area).
3. Queue alternative: `POST /submit` -> `GET /status/{id}` -> `GET /result/{id}`. Cancel via `POST /cancel/{id}`.
4. Save working files under `studio/dist/`. Reference generation outputs by their `/output/*.png` URL. Never commit base64 blobs.

Return image URL, prompt, seed, size, and model (`moss_sft_4step` / `z_image_turbo` / `ideogram_4_6_q4`).
Result payload also carries `timings.prompt_expanded` (MOSS PE ran or not) and
`timings.reference_count` (Ideogram).
