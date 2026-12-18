# WCD Creative Studio

Art-direction studio that talks to the **White Crane Generation** inference
API. An `art-director` orchestrator routes briefs to `studio-designer` (visual
+ image generation) and `studio-engineer` (build + verify) — backed by
vendored skill libraries and the White Crane Generation API server (MOSS
default T2I, Z-Image Turbo optional T2I, Ideogram 4.6 I2I, prompt expansion).

White Crane Studio source repo is untouched (read-only copy source).

## Workflow: API → agents → output

```
1. Check API           GET {API}/health → models map
2. Brief director      art-director clarifies audience/surface/brand, classifies design-only|build-ready|image-gen
3. Designer generates  POST {API}/submit {prompt, model, image_size, seed} → poll /status → GET /result → save studio/dist/
4. Icons               mastericons MCP (lucide line, recolor to brand tokens)
5. Engineer verifies   contract intact, py_compile/pytest, curl {API}/health, returns diff + logs
6. Director approves   brand contract holds + verify logs pass
```

Inference API: `http://192.168.1.202:8100` · Swagger: `http://192.168.1.202:8100/docs` · UI: `http://192.168.1.202:8100`.

## Quickstart

1. Check the API: `curl http://192.168.1.202:8100/health`
2. Open this folder in opencode (run opencode here). Quit + restart opencode after config change.
3. Brief: `art-director` routes to designer/engineer via Task. Designer owns image prompts (prompt + model + size + seed).
4. Sample: open `studio/dist/shiba-cafe-deck/index.html`.

## Layout

- `server.py` / `app.py` / `config.py` — a Windows-adapted copy of the White
  Crane Generation async queue API (`/submit → /status → /result`, sync
  `/generate`, `/health`, `/api/history`, `/output/*`). The inference API is
  served by the White Crane Generation repo
  (`ChairmanWCD/white-crane-generation`, macOS / Apple Silicon MLX) with
  three backends — MOSS-Image-SFT default (T2I), Z-Image Turbo optional (T2I,
  internal), Ideogram 4.6 (I2I edits, 1–3 `references`) — plus prompt
  expansion for short MOSS prompts.
- `setup.ps1` / `start.ps1` / `requirements_zimage.txt` — Windows install + launcher for the copy above (RTX 5070 12GB, CPU offload, `MAX_IMAGE_SIDE=1024`)
- `static/index.html` — web UI
- `opencode.json` — default_agent art-director, skills paths, LAN inference permissions, mastericons MCP
- `.opencode/agents/` — `art-director.md` (orchestrator, no edits), `studio-designer.md`, `studio-engineer.md`
- `.opencode/skills/wc-*` — brand, decks, ui, image-gen, eng-backend, eng-verify, eng-ops
- `.opencode/vendor/` — **slim subset** (see `VENDOR_SLIM.md`): open-design skills/design-templates/craft/prompt-templates/design-systems + claude-skills engineering. Full 267MB vendor stays in White Crane Studio; rsync if needed.
- `studio/dist/shiba-cafe-deck/` — sample workflow output (see below)

## Agents

- **art-director** (primary, edit/bash deny): clarify brief → classify → delegate via Task → reconcile with explicit deltas → approve on brand + logs.
- **studio-designer** (visual + gen): consults local vendor knowledge, `GET /health`, `POST /submit|/generate`, saves under `studio/dist/`, inlines lucide SVGs, returns files + prompts/seeds/sizes + handoff.
- **studio-engineer** (code): `zero-hallucination-coder` Discuss→Map→Decompose→Execute→Verify, `senior-qa`/`code-reviewer`/`api-test-suite-builder`, `dependency-auditor`/`performance-profiler`. Never executes `_quarantined/` scripts. Verifies with `py_compile`/`pytest` + `curl /health`.

Image sizes: `square_hd` 1024×1024, `portrait_4_3` 896×1152, `portrait_16_9` 768×1344, `landscape_4_3` 1152×896, `landscape_16_9` 1344×768, `portrait_1080p` 1088×1920, `landscape_1080p` 1920×1088, or custom `{width, height}` 256–1920 in multiples of 32 (max 1920×1088 area).

Models: `moss` (default T2I, 4-step LoRA; short prompts auto-expanded), `zimage` (optional T2I, internal only), `ideogram` (I2I edit, requires 1–3 `references` data URIs / URLs; refer to them as `<Picture 1>`, ...). Result `model` values: `moss_sft_4step`, `z_image_turbo`, `ideogram_4_6_q4`.

## Sample workflow: Mame & Mug Shiba Inu Cafe deck

`studio/dist/shiba-cafe-deck/index.html` — 7-slide 16:9 HTML deck (arrows/click/dots/Home/End, `P` print). Tokens: paper `#FAF4E8`, wood `#8B5E34`, accent shiba-orange `#E07A3F`, ink `#231A11`, Baloo 2 + Inter.

| Asset | Prompt head | Size | Seed |
|---|---|---|---|
| `assets/hero.png` | cozy kissaten interior, 2 shibas, noren light, no text | landscape_16_9 1344×768 | 12 |
| `assets/shiba-cream.png` | cream shiba portrait, cream bg, no text | square_hd 1024×1024 | 21 |
| `assets/shiba-red.png` | red shiba portrait, no text | square_hd 1024×1024 | 22 |
| `assets/shiba-blacktan.png` | black-tan shiba portrait, no text | square_hd 1024×1024 | 23 |
| `assets/menu-latte.png` | paw latte art + dorayaki overhead, no text | landscape_4_3 1152×896 | 34 |

Icons (lucide line, `stroke=currentColor`): `lucide-paw-print, lucide-coffee, lucide-dog, lucide-bone, lucide-pin, lucide-clock, lucide-heart, lucide-camera` — 8 IDs, 27 instances. Full token/contract log: `studio/dist/shiba-cafe-deck/DESIGN.md`.

Replay: `POST /submit` → poll `/status/{id}` → `GET /result/{id}` → download `/output/*.png` → copy to `assets/`. Use `/generate` only for quick sync tests (blocks ~3 min).

---

## API reference — White Crane Generation

The inference server is the **White Crane Generation** API
(`ChairmanWCD/white-crane-generation`, macOS / Apple Silicon MLX) serving
`http://192.168.1.202:8100`. WCD Creative Studio does not run inference
itself; every agent calls this API.

### Engines

- **Text-to-image — MOSS-Image-SFT** (default): MLX 8-bit + 4-step LoRA, ~74 s at 1024², ~175 s at 1920×1088, one subprocess per job. Short prompts (<25 words) are auto-expanded by an ephemeral Qwen3.5-9B via MLX-LM (`timings.prompt_expanded`); detailed prompts are used as written. Failures fall back to raw.
- **Text-to-image — Z-Image Turbo** (optional, internal): on-demand persistent worker, `model=zimage`, stopped after idle. Not exposed in Discord.
- **Image-to-image — Ideogram 4.6** (edits): 4-step MLX Q4 via DiffusionBear, `model=ideogram`, 1–3 reference images (`references` data URIs or http(s) URLs), fixed 4 steps. References with any other model → HTTP 422.

### API endpoints

Base URL: `http://192.168.1.202:8100`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Web UI |
| `GET` | `/health` | `{status: ok, models: {moss_sft_4step, z_image_turbo, ideogram_4_6_q4}}` / 503 while loading |
| `POST` | `/generate` | Sync generation, inline result |
| `POST` | `/submit` | Async submit → `request_id` |
| `GET` | `/status/{id}` | `IN_QUEUE/IN_PROGRESS/COMPLETED/FAILED` |
| `GET` | `/result/{id}` | Result when COMPLETED |
| `POST` | `/cancel/{id}` | Cancel queued job |
| `GET` | `/api/history` | Recent outputs (20) |
| `GET` | `/output/{file}` | Static image |
| `GET` | `/docs` | Swagger UI |

Submit fields: `prompt*`, `model` (`moss` | `zimage` | `ideogram`, def `moss`),
`image_size` (presets above, or custom), `num_inference_steps` 1–10 (def 9;
Z-Image only — MOSS fixed 4, Ideogram fixed 4), `guidance_scale` 0–20 (def 0),
`negative_prompt`, `seed`, `references` (Ideogram only, 1–3), `num_images` 1–4,
`output_format` png|jpeg, `sync_mode`.

Result payload: `images` (`url` / `base64_data`, `width`, `height`,
`content_type`), `seed`, `prompt`, `model`, `timings` (`generation_seconds`,
`num_images`, `num_inference_steps`, `prompt_expanded`, `reference_count`).

Example:

```bash
curl -s -X POST http://192.168.1.202:8100/submit \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"a serene mountain lake at dawn","model":"moss","image_size":"landscape_1080p"}'
```

### Troubleshooting

- API unreachable → check the White Crane Generation server on `192.168.1.202:8100` (`curl /health`)
- `503` from `/health` → the server is still starting or its startup failed; see the server logs on the Mac
- `422` on submit → check `model`, `references` (Ideogram needs 1–3) and size rules (multiples of 32, max 1920×1088)
- `429` → queue is full (`MAX_QUEUE_SIZE=100`); wait and retry
- `model=zimage` job slow (~110–130 s, first job ~90 s extra warmup) → expected; MOSS is the default

## License

Server wrapper; Z-Image-Turbo © Tongyi-MAI/Alibaba — see [model card](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo). MOSS-Image, the lvladikov 4-step LoRA and the Qwen3.5 expander weights are Apache-2.0; Ideogram is non-commercial — personal use only.