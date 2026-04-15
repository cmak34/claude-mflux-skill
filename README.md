# claude-mflux-skill

A [Claude Code](https://claude.com/claude-code) skill that teaches Claude to generate and edit images locally on Apple Silicon using [mflux](https://github.com/filipstrand/mflux) — no API keys, no cloud.

This is a **thin-layer** skill: just a `SKILL.md`. No wrapper binary, no Python package, no dependencies of its own. Claude invokes the `mflux-*` CLI binaries directly with opinionated defaults documented in the skill.

## Requirements

- macOS Apple Silicon (M1 or later)
- [mflux](https://github.com/filipstrand/mflux) installed and on `PATH`

## Install mflux

```bash
uv tool install mflux
# or
pip install mflux
```

First image generation downloads model weights from Hugging Face (~6 GB for `schnell` 4-bit). Subsequent runs are fast.

## Install the skill

Symlink (or clone) this repo into `~/.claude/skills/`:

```bash
git clone https://github.com/cmak34/claude-mflux-skill ~/.claude/skills/claude-mflux-skill
# or, if you already have it locally:
ln -s /path/to/claude-mflux-skill ~/.claude/skills/claude-mflux-skill
```

Reload Claude Code. The skill will be auto-discovered via `SKILL.md`.

## Try it

In Claude Code:

```
generate an image of a neon-lit tokyo street at night, 35mm film
```

```
make a 512x512 image of a small red apple on a white plate, seed 1
```

```
edit ~/Desktop/photo.png so the sky is purple
```

```
inpaint a red hat onto ~/portrait.png using ~/mask.png as the mask
```

```
upscale ~/Downloads/small.png
```

Claude will pick up the skill, invoke the right `mflux-*` binary with sensible defaults, and write results to `./output/mflux_<timestamp>.png`.

## Gated models (FLUX.1-dev)

`schnell` works out of the box. For `dev` (higher quality, non-commercial license):

1. Accept the license at <https://huggingface.co/black-forest-labs/FLUX.1-dev>.
2. `huggingface-cli login` (or `export HF_TOKEN=hf_...`).

## What this skill actually does

- Documents every mflux subcommand (`generate`, `kontext`, `controlnet`, `depth`, `fill`, `upscale`, plus Qwen / Z-Image / Fibo variants) with correct, verified flags.
- Gives Claude opinionated defaults (schnell, quantize 4, 4 steps, 1024×1024, timestamped filenames, always `--metadata`).
- Lists known gotchas (kontext uses `--image-path` not `--reference`; quantize can't be `none`; upscale requires a prompt).

It does **not** ship code — it's pure instructions for the model.

## Author

**Hugo Mak** — [cmak34@my.centennialcollege.ca](mailto:cmak34@my.centennialcollege.ca)

## Credits

- [mflux](https://github.com/filipstrand/mflux) by @filipstrand — does all the actual image generation.
- [claude-polly-skill](https://github.com/cmak34/claude-polly-skill) — structural reference.

## License

MIT — see [LICENSE](./LICENSE).
