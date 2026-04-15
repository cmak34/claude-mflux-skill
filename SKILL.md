---
name: claude-mflux-skill
description: Generate and edit images locally on Apple Silicon by invoking mflux CLI binaries directly (FLUX, Qwen-Image, Z-Image-Turbo). Use when user wants to create an image from a prompt, edit/inpaint an image, guide generation with ControlNet or a depth map, or upscale. Apple Silicon only.
---

# claude-mflux-skill — Local FLUX via mflux

This skill is a **thin layer**: it does not ship a wrapper CLI. It teaches you how to invoke [mflux](https://github.com/filipstrand/mflux) binaries directly with good defaults. mflux must already be installed (`uv tool install mflux` or `pip install mflux`).

## When to use

- User says "generate an image of X", "make me a picture of X", or similar
- User wants to edit, inpaint, upscale, or ControlNet-guide an image
- Requests happening on an Apple Silicon Mac (this skill will not work elsewhere)

## Preflight

Before generating, run `which mflux-generate` — if missing, tell the user: `mflux not found. Install with:  uv tool install mflux`.

## Conventions (apply to every invocation)

- **Output dir:** `./output/` (create if missing: `mkdir -p output`)
- **Filename:** `output/mflux_$(date +%Y%m%d_%H%M%S).png` — timestamp avoids collisions
- **Always pass `--metadata`** so generation parameters are embedded in the PNG (reproducibility)
- **Default model:** `schnell` (Apache-2.0, fast, no auth required)
- **Default quantize:** `4` (compact footprint)
- **Default steps:** `4` for schnell, `20–25` for dev
- **Default dims:** `1024 x 1024` unless user specifies
- **Reproducibility:** pass `--seed <int>` when the user asks to recreate or iterate on a result

## Subcommands — invocation reference

All share `--model`, `--quantize`, `--steps`, `--width`, `--height`, `--seed`, `--guidance`, `--lora-paths`, `--lora-scales`, `--prompt`, `--metadata`, `--output`.

### Text → image (default)

```bash
mflux-generate \
  --model schnell --quantize 4 --steps 4 \
  --width 1024 --height 1024 \
  --prompt "<PROMPT>" \
  --metadata \
  --output output/mflux_$(date +%Y%m%d_%H%M%S).png
```

For higher quality (gated model, requires `HF_TOKEN`):
```bash
--model dev --steps 20 --guidance 3.5
```

### Prompt-based image edit (Kontext)

Input image via `--image-path` (not `--reference`).

```bash
mflux-generate-kontext \
  --model dev --quantize 4 --steps 20 \
  --image-path <INPUT.png> \
  --prompt "<EDIT INSTRUCTION>" \
  --metadata \
  --output output/mflux_$(date +%Y%m%d_%H%M%S).png
```

### Inpainting (Fill)

Source + mask. White pixels in the mask = regions to regenerate.

```bash
mflux-generate-fill \
  --model dev --quantize 4 --steps 20 --guidance 30 \
  --image-path <SOURCE.png> \
  --masked-image-path <MASK.png> \
  --prompt "<WHAT TO FILL>" \
  --metadata \
  --output output/mflux_$(date +%Y%m%d_%H%M%S).png
```

### Depth-guided

```bash
mflux-generate-depth \
  --model dev --quantize 4 --steps 20 --guidance 10 \
  --depth-image-path <DEPTH.png> \
  --prompt "<PROMPT>" \
  --metadata \
  --output output/mflux_$(date +%Y%m%d_%H%M%S).png
```

Omit `--depth-image-path` and pass `--image-path <SRC.png> --save-depth-map` to let mflux compute a depth map first.

### ControlNet (canny)

`--model` is **required** for controlnet. There is no `--type` flag; ControlNet operates on canny edges of the provided image.

```bash
mflux-generate-controlnet \
  --model dev --quantize 4 --steps 20 \
  --controlnet-image-path <CONTROL.png> \
  --controlnet-strength 0.7 \
  --prompt "<PROMPT>" \
  --metadata \
  --output output/mflux_$(date +%Y%m%d_%H%M%S).png
```

### Upscale

mflux-upscale is built on ControlNet, so it **requires a prompt** describing the image being upscaled.

```bash
mflux-upscale \
  --model dev --quantize 4 --steps 20 \
  --controlnet-image-path <SOURCE.png> \
  --prompt "<DESCRIBE SOURCE>" \
  --metadata \
  --output output/mflux_$(date +%Y%m%d_%H%M%S).png
```

### Other variants

- `mflux-generate-qwen` / `mflux-generate-qwen-edit` — Qwen-Image family
- `mflux-generate-z-image-turbo` — Z-Image Turbo (fast)
- `mflux-generate-redux` — image variation from reference
- `mflux-generate-in-context` — in-context examples
- `mflux-generate-fibo` — Fibo variant

All accept the same common flags above. Run `<binary> --help` if flags beyond the common set are needed.

## LoRAs

`--lora-paths` and `--lora-scales` accept multiple values, positionally paired:

```bash
--lora-paths ./loras/style.safetensors ./loras/character.safetensors \
--lora-scales 0.8 0.6
```

Paths can also be HuggingFace repo IDs (`org/repo`) or `repo:filename.safetensors` collection format.

Built-in LoRA styles are available via `--lora-style` (one of: `couple`, `font`, `home`, `identity`, `illustration`, `portrait`, `ppt`, `sandstorm`, `sparklers`, `storyboard`).

## Gated models (`--model dev`)

FLUX.1-dev is license-gated on Hugging Face. First-time setup for the user:
1. Accept the license at <https://huggingface.co/black-forest-labs/FLUX.1-dev>.
2. `huggingface-cli login` (or set `HF_TOKEN=hf_...` in the shell environment).

If you try `--model dev` and see an auth error, point the user to these steps.

## Quantize values

Valid: `3`, `4`, `5`, `6`, `8`. Omit the flag for full precision. `none` is **not** a valid value — just leave `--quantize` off.

## First-run expectation

On the first call for a given model/quantize, mflux downloads weights from Hugging Face to `~/.cache/huggingface/`. Schnell 4-bit is ~6 GB; dev is larger. Expect a one-time delay. Subsequent runs are fast.

## Cleanup

Standard shell. Only touch the `mflux_*` glob to avoid deleting unrelated files:

```bash
# Preview
ls -la output/mflux_*.png

# Delete all generated PNGs
rm output/mflux_*.png

# Delete generated files older than 7 days
find output -name "mflux_*.png" -mtime +7 -delete
```

## What not to do

- Don't use `--quantize none` — omit the flag instead.
- Don't use `--reference` for kontext — the flag is `--image-path`.
- Don't use `--controlnet-type` — no such flag exists.
- Don't overwrite existing output files — always use a fresh timestamp.
- Don't run on non-Apple-Silicon. mflux uses MLX and won't work.

## Verifying a result

After generation completes, the PNG path printed by mflux is the result. Offer to open it (`open output/mflux_*.png`) so the user can see it immediately.
