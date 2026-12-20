# Hermes Skills — mlops

**12 skills · 1.1 MB** — every skill from the `mlops` category of a Hermes Agent profile's skills directory, published as a standalone repository.

Part of the [**hermes-skills**](https://github.com/Ali-kahnamoye/hermes-skills) archive, which holds all categories in one place.

Each folder is a complete skill: the `SKILL.md` the agent reads, plus whatever that skill needs at
runtime — reference files, scripts, templates and assets. Nothing is summarised or trimmed.

## Install

```bash
# Linux / macOS / Git Bash
./install.sh                 # every skill in this repository
./install.sh archify         # just one
```

```powershell
# Windows / PowerShell
pwsh -File ./install.ps1
pwsh -File ./install.ps1 -Name archify,remotion
```

Skills are copied to `<skills-dir>/mlops/<skill>/` under the Hermes skills directory —
`%LOCALAPPDATA%\hermes\skills` on Windows, `~/.hermes/skills` elsewhere. Set `HERMES_SKILLS` to
point at a different directory. Restart Hermes (or start a new session) to pick them up.

## Layout

```
skills/mlops/<skill-name>/
├── SKILL.md        # frontmatter (name / description / tags) + the instructions
├── references/     # long-form references the SKILL.md points to
├── scripts/        # executables the skill runs
├── templates/      # ready-made templates
└── assets/         # images, fonts, sample data
```

## Skills

| Skill | What it covers | Size |
|---|---|---:|
| [`clip`](skills/mlops/clip/) | OpenAI's model connecting vision and language. Enables zero-shot image classification, image-text matching, and cross-modal retrieval. Trained on… | 12 KB |
| [`evaluating-llms-harness`](skills/mlops/evaluation/evaluating-llms-harness/) | lm-eval-harness: benchmark LLMs (MMLU, GSM8K, etc.). | 57 KB |
| [`faiss`](skills/mlops/faiss/) | Fast vector similarity search at billion scale. | 11 KB |
| [`flash-attention`](skills/mlops/flash-attention/) | Speed up long-sequence transformer training and inference. | 25 KB |
| [`huggingface-hub`](skills/mlops/huggingface-hub/) | Expert knowledge for the Hugging Face Hub ecosystem including HTTP/curl API usage, Python/JavaScript SDKs, Spaces apps (Gradio, Docker), model… | 248 KB |
| [`lambda-labs`](skills/mlops/lambda-labs/) | On-demand GPU cloud instances for ML training. | 38 KB |
| [`llama-cpp`](skills/mlops/inference/llama-cpp/) | llama.cpp local GGUF inference + HF Hub model discovery. | 43 KB |
| [`pytorch-fsdp`](skills/mlops/pytorch-fsdp/) | Fully sharded data-parallel training for large models. | 487 KB |
| [`pytorch-lightning`](skills/mlops/pytorch-lightning/) | Clean training loops with built-in distributed support. | 43 KB |
| [`saelens`](skills/mlops/saelens/) | Train sparse autoencoders to interpret model features. | 33 KB |
| [`serving-llms-vllm`](skills/mlops/inference/serving-llms-vllm/) | vLLM: high-throughput LLM serving, OpenAI API, quantization. | 35 KB |
| [`weights-and-biases`](skills/mlops/weights-and-biases/) | Track ML experiments with automatic logging, visualize training in real-time, optimize hyperparameters with sweeps, and manage model registry with… | 58 KB |

## Updating this repository

```bash
./tools/sync.sh        # re-copy this category from the live profile, rebuild README + index.json
```

```powershell
pwsh -File ./tools/sync.ps1
```

## Licensing

Every skill keeps its own `author`, `license` and `source` fields in its `SKILL.md` frontmatter.
This repository only packages them; it does not relicense anything. See [`NOTICE.md`](NOTICE.md).

_Last synced: 2026-12-20_
