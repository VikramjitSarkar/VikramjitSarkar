# Hi, I'm Vikramjit 👋

**Software developer & local AI researcher. Big models, everyday hardware, honest numbers.**

I research new open AI models and how to run them on normal machines: a **MacBook Pro M5 (32GB)** and an **RTX 4080 SUPER PC (16GB VRAM + 32GB RAM)**. Every test is published with the real results: tokens per second, memory use, crashes and the fixes. Before AI, I spent years building mobile and web apps (Flutter, iOS, Android, web), and I still build them, now with AI in the loop.

[![YouTube](https://img.shields.io/badge/YouTube-IamVikramjit-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@IamVikramjit)
[![Website](https://img.shields.io/badge/Website-vikramjitsarkar.github.io-e0915a?logo=googlechrome&logoColor=white)](https://vikramjitsarkar.github.io)
[![X](https://img.shields.io/badge/X-@VikramjitSarkar-000000?logo=x&logoColor=white)](https://x.com/VikramjitSarkar)
[![Instagram](https://img.shields.io/badge/Instagram-@iam.vikramjit-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/iam.vikramjit/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-bikramjitsarkar-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/bikramjitsarkar)

## 🚀 My AI models

| Model | What it is |
|---|---|
| [**V AI**](https://huggingface.co/bikramjitsarkar/V-AI-35B-A3B) | My coding AI, fine-tuned from Qwen 4 35B. It runs on your own PC, works with coding tools and reads images. It solved 79% of my coding test, against 76% for the base model. [Download for llama.cpp and LM Studio](https://huggingface.co/bikramjitsarkar/V-AI-35B-A3B-GGUF) |
| [**Vikram-MTP**](https://huggingface.co/bikramjitsarkar/Qwen4-35B-A3B-Vikram-MTP-16GB-GGUF) | A 1 GB helper file that makes Qwen 4 35B write faster on 16GB graphics cards. In my code test on an RTX 4080 SUPER it reached 167.9 tokens per second, against 86.7 without MTP. [Commands and results](https://github.com/VikramjitSarkar/qwen4-35b-16gb-llamacpp) |

Both are free to download.

## 🔬 What I'm researching now

**A local engine for huge Mixture-of-Experts (MoE) models on everyday hardware.**

Models like Qwen 3.8 177B are far bigger than a normal PC's memory, but only a small slice of them (10 of 512 experts) works on each token. My engine builds on llama.cpp and tunes itself to the machine it runs on:

- **Expert placement:** finds how many expert layers fit on the GPU (`-ncmoe`) and keeps the rest in RAM
- **SSD streaming:** reads cold experts from the SSD with `mmap` when the model is bigger than RAM + VRAM
- **Cache reuse:** never re-reads a prompt it has already seen (agentic coding re-sends the same context constantly)
- **One app:** chat, coding agents with tools, and an OpenAI-compatible API, all offline

It's in active development. Results and releases will land here and on YouTube.

## 🆕 Latest updates

- **Nov 2026:** Ran **Qwen 3.8 Flash Next 177B (76 GB)** on a 16GB GPU with plain llama.cpp: 2.5 hours, no crash, built a full website. [Video](https://youtu.be/5zDrZ5MRZgM) · [llama.cpp discussion](https://github.com/ggml-org/llama.cpp/discussions/32762) · [Hugging Face results](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF/discussions/79)
- **Oct 2026:** [Trained my own AI on a MacBook Pro M5](https://youtu.be/zM2mLK4g8sw) with Apple MLX + LoRA, a free step-by-step lesson
- **Oct 2026:** [A 35B model on a 16GB GPU at ~80 tok/s](https://youtu.be/ZypAda9_w-c) (Qwen 3.6 35B-A3B, MoE offload)
- **Oct 2026:** [5 months of local AI coding on a 32GB MacBook](https://youtu.be/P_zM6ViunxA): Qwen 3.8 27B built a Minecraft clone from one prompt
- **Oct 2026:** [DGX Spark vs Mac Studio M5 Ultra for local AI](https://youtu.be/tWgC0OA2RbQ): memory bandwidth decides it
- **Oct 2026:** [Why your Mac crashes running local AI](https://youtu.be/fD8KuCMvtBU): it's the KV cache, not the model

## 📊 Latest benchmark: a 177B model on a 16GB GPU

**Qwen 3.8 Flash Next 177B (IQ3_XXS, 75.8 GB file) on an RTX 4080 SUPER 16GB + 32GB DDR5**, plain llama.cpp b11900 (CUDA), Windows 11. On paper it can't fit (16 + 32 = 48 GB for a 76 GB model). It runs because it's an MoE model and `mmap` streams the cold experts from the SSD.

```bash
llama-server -m Qwen3.8-Flash-Next-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf --port 8090 -c 65536 -np 1 --jinja \
  -ngl 99 --fit off -fa on -ctk q8_0 -ctv q8_0 --load-mode mmap --cache-ram 0 \
  -b 2048 -ub 2048 --cache-reuse 256 -ncmoe 42 -t 12
```

| Setting (same 2K prompt) | Generation | VRAM |
|---|---|---|
| `--cpu-moe` (all experts in RAM) | 11.2 tok/s | |
| `-ncmoe 42` | **15.2 tok/s (+36%)** | 13.2 GB |

**2.5-hour agentic coding run (OpenCode, 39 model calls):**
- 18.2 tok/s average generation (22.6 best), 32.7 tok/s prompt processing
- RAM at 31.4 / 31.6 GB the whole time: no OOM, no crash
- GPU only 24% busy (59 °C peak, ~124 Wh): for giant MoE models the bottleneck is RAM/SSD, not the GPU
- `--cache-reuse` reused 1.08M tokens, saving about 9 hours
- Built a full website from one prompt: **10/10** on the first try. Then its own "fix" round broke the card animation, and it reported "nothing broken" twice. It reads code; it never sees the page.

<details>
<summary>Previous benchmark: Qwen 3.6 35B-A3B on the same 16GB GPU (~80 tok/s)</summary>

**Qwen 3.6 35B-A3B (UD-Q4_K_XL, 22.4 GB file) on an RTX 4080 SUPER 16GB + 32GB RAM**, llama.cpp b11900, MoE experts offloaded to RAM (`-ncmoe 16`, 64K context, q8_0 KV cache):

| Prompt tokens | Prompt processing | Time to first token | Generation |
|---|---|---|---|
| 2,056 | 1,782 tok/s | 1.15 s | 79.6 tok/s |
| 8,303 | 1,829 tok/s | 4.5 s | 80.5 tok/s |
| 20,964 | 2,068 tok/s | 10.1 s | 77.4 tok/s |

Same model on the MacBook Pro M5 32GB: ~40 tok/s (vs ~17 tok/s for a dense 27B).
Full config and discussion: [Hugging Face thread](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF/discussions/31)

</details>

## 🛠️ Things built with local AI

| Repo | What it is |
|---|---|
| [free-local-ai-coding-mac](https://github.com/VikramjitSarkar/free-local-ai-coding-mac) | Free local AI coding agent on a Mac: LM Studio + OpenCode config, commands and fixes |
| [qwen3.8-minecraft](https://github.com/VikramjitSarkar/qwen3.8-minecraft) | Three.js Minecraft clone written by Qwen 3.8 27B running locally on a MacBook Pro M5 |
| [qwen3.8-universe](https://github.com/VikramjitSarkar/qwen3.8-universe) | Interactive universe website written by Qwen 3.8 27B, fully offline |
| [VikramjitSarkar.github.io](https://github.com/VikramjitSarkar/VikramjitSarkar.github.io) | My website: every local AI test, with results |

## 🧰 What I work with

**Local AI:** llama.cpp · LM Studio · oMLX / MLX · Ollama · OpenCode · ComfyUI
**Apps:** Flutter · iOS · Android · Next.js · Firebase
**Tools:** Python · Rust · ffmpeg · Playwright · HyperFrames

## 📫 Contact

- Collabs and business: thevikeffect@gmail.com
- 📫 Email: bikramjitsarkar2@gmail.com
- Whatsapp: +919830753207
- 💞️ Open to collaborating on Flutter and local-AI projects
