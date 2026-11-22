# Hi, I'm Vikramjit 👋

**Local AI on real machines. Honest numbers.**

I run open AI models on my own hardware, a **MacBook Pro M5 (32GB)** and an **RTX 4080 SUPER PC (16GB)**, and publish the real results: tokens per second, memory use, crashes and the fixes. I also build apps with AI (Flutter, web) and test what local coding models can really do.

[![YouTube](https://img.shields.io/badge/YouTube-IamVikramjit-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@IamVikramjit)
[![Website](https://img.shields.io/badge/Website-vikramjitsarkar.github.io-e0915a?logo=googlechrome&logoColor=white)](https://vikramjitsarkar.github.io)
[![X](https://img.shields.io/badge/X-@VikramjitSarkar-000000?logo=x&logoColor=white)](https://x.com/VikramjitSarkar)
[![Instagram](https://img.shields.io/badge/Instagram-@iam.vikramjit-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/iam.vikramjit/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-bikramjitsarkar-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/bikramjitsarkar)

## Latest benchmark: a 177B model on a 16GB GPU

**Qwen 3.8 Flash Next 177B (IQ3_XXS, 75.8 GB file) on an RTX 4080 SUPER 16GB + 32GB DDR5**, plain llama.cpp b11900 (CUDA), Windows 11. On paper it can't fit (16 + 32 = 48 GB for a 76 GB model). It runs because it's a Mixture-of-Experts model (10 of 512 experts per token) and `mmap` streams the cold experts from the SSD.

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

📺 Video: [How to Run Qwen 3.8 177B Locally on 16GB VRAM](https://youtu.be/5zDrZ5MRZgM) · 💬 [llama.cpp discussion](https://github.com/ggml-org/llama.cpp/discussions/32762) · 🤗 [Hugging Face results](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF/discussions/79)

<details>
<summary>Previous benchmark: Qwen 3.6 35B-A3B on the same 16GB GPU (~80 tok/s)</summary>

**Qwen 3.6 35B-A3B (UD-Q4_K_XL, 22.4 GB file) on an RTX 4080 SUPER 16GB + 32GB RAM**, llama.cpp b11900, MoE experts offloaded to RAM (`-ncmoe 16`, 64K context, q8_0 KV cache):

| Prompt tokens | Prompt processing | Time to first token | Generation |
|---|---|---|---|
| 2,056 | 1,782 tok/s | 1.15 s | 79.6 tok/s |
| 8,303 | 1,829 tok/s | 4.5 s | 80.5 tok/s |
| 20,964 | 2,068 tok/s | 10.1 s | 77.4 tok/s |

Same model on the MacBook Pro M5 32GB: ~40 tok/s (vs ~17 tok/s for a dense 27B).
Full config and discussion: [Hugging Face thread](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF/discussions/31) · Video: [I Ran a 35B AI Model on a 16GB GPU](https://www.youtube.com/watch?v=ZypAda9_w-c)

</details>

## Things built with local AI

| Repo | What it is |
|---|---|
| [free-local-ai-coding-mac](https://github.com/VikramjitSarkar/free-local-ai-coding-mac) | Free local AI coding agent on a Mac: LM Studio + OpenCode config, commands and fixes |
| [qwen3.8-minecraft](https://github.com/VikramjitSarkar/qwen3.8-minecraft) | Three.js Minecraft clone written by Qwen 3.8 27B running locally on a MacBook Pro M5 |
| [qwen3.8-universe](https://github.com/VikramjitSarkar/qwen3.8-universe) | Interactive universe website written by Qwen 3.8 27B, fully offline |
| [VikramjitSarkar.github.io](https://github.com/VikramjitSarkar/VikramjitSarkar.github.io) | My website: every local AI test, with results |

## What I work with

llama.cpp · LM Studio · oMLX / MLX · Ollama · OpenCode · ComfyUI · HyperFrames · Flutter · Python · ffmpeg · Playwright

## Contact

- Collabs and business: thevikeffect@gmail.com
- 📫 Email: bikramjitsarkar2@gmail.com
- Whatsapp: +919830753207
- 💞️ Open to collaborating on Flutter and local-AI projects
