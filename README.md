<div align="center">

<a href="https://huggingface.co/bikramjitsarkar/V-AI-35B-A3B"><img src="assets/v-ai-banner.png" alt="V AI: a fast coding AI that runs on your own PC. 35B model, 1M token context, reads images." width="100%"/></a>

# Vikramjit Sarkar

**I created V AI, a coding AI that runs on your own PC, and Vikram-MTP, which makes it write faster.**

I am a software developer. I build AI models, apps, games and software.

[![Download V AI](https://img.shields.io/badge/Download-V%20AI-00907a?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/bikramjitsarkar/V-AI-35B-A3B-GGUF)
[![Download Vikram-MTP](https://img.shields.io/badge/Download-Vikram--MTP-257de0?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/bikramjitsarkar/Qwen4-35B-A3B-Vikram-MTP-16GB-GGUF)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/bikramjitsk)

[YouTube](https://www.youtube.com/@IamVikramjit) · [Website](https://vikramjitsarkar.github.io) · [Hugging Face](https://huggingface.co/bikramjitsarkar) · [X](https://x.com/VikramjitSarkar) · [Instagram](https://www.instagram.com/iam.vikramjit/)

</div>

## V AI

V AI is my coding model. It runs on your own PC, so there is no account, no monthly fee, and your code stays on your machine.

- **Made for coding.** Trained on coding and bug-fixing problems that a model gets right only some of the time.
- **Works with your tools.** Coding agents, web, browser and file tasks.
- **Reads images.** Send it a screenshot, a design or a photo.
- **Free to use.** Apache 2.0, for personal and commercial work.

### Made by V AI

Each one came from a single prompt, on the first try, with no edits.

| Space game | 3D floating island | Budget app |
|:---:|:---:|:---:|
| <img src="assets/demo-game.png" alt="Star Courier, a space arcade game made by V AI"/> | <img src="assets/demo-island.png" alt="A 3D floating island at sunset made by V AI"/> | <img src="assets/demo-budget.png" alt="A budget app with charts made by V AI"/> |
| 35 seconds | 47 seconds | 47 seconds |

### Test results

| Test | V AI | Its base model |
|---|:---:|:---:|
| Coding tasks solved | **127 of 160** | 122 of 160 |
| Bugs fixed in a real app | **20 of 20** | 19 of 20 |
| Writing speed, both with Vikram-MTP | **187 tokens/s** | 177 tokens/s |
| Time for the full test | **31 min** | 36 min |

My own tests on one PC: RTX 4080 SUPER 16GB and 32GB RAM, 4-bit files. The [V AI page](https://huggingface.co/bikramjitsarkar/V-AI-35B-A3B-GGUF#results) has all the numbers, including the tests where both scored the same.

<details>
<summary><b>Run V AI on your PC</b></summary>

<br>

You need [llama.cpp](https://github.com/ggml-org/llama.cpp/releases), build b13043 or newer. These are the settings from my PC. Change them freely for yours. The model does not have to fit on your graphics card, because llama.cpp shares it with your RAM and SSD.

```bash
hf download bikramjitsarkar/V-AI-35B-A3B-GGUF V-AI-35B-A3B-v2-Q4_K_M.gguf --local-dir .
```

```bash
llama-server -m V-AI-35B-A3B-v2-Q4_K_M.gguf --spec-type draft-mtp --spec-draft-n-max 4 -ngl 99 --n-cpu-moe 32 --moe-cache-mib 5632 --moe-cache-cpu-share 0.5 -c 16384 -b 512 -ub 512 -fa on -ctk q8_0 -ctv q8_0 --load-mode none -np 1 --jinja --port 8080
```

Then open `http://localhost:8080` and start chatting.

</details>

## Vikram-MTP

Vikram-MTP is a 1 GB helper file. It guesses the next words and the main model checks every guess, so the text comes out faster. It works with V AI and with its base model.

| Code test on an RTX 4080 SUPER 16GB | Speed |
|---|:---:|
| Base model without MTP | 87 tokens/s |
| Base model with Vikram-MTP | **168 tokens/s** |

V AI already has its own MTP inside. In its own test it wrote at 178 tokens/s without any extra file, and at 187 with Vikram-MTP.

[Download](https://huggingface.co/bikramjitsarkar/Qwen4-35B-A3B-Vikram-MTP-16GB-GGUF) · [Commands and all results](https://github.com/VikramjitSarkar/vikram-mtp)

## V Studio

My app for running AI on your own computer. Coming soon.

## More projects

| Project | What it is |
|---|---|
| [Free AI coding on a Mac](https://github.com/VikramjitSarkar/free-local-ai-coding-mac) | Setup, commands and fixes for a free coding agent |
| [Local AI settings](https://github.com/VikramjitSarkar/local-llm-configs) | My tested settings, including a 177B model on a 16GB graphics card |
| [Block world game](https://github.com/VikramjitSarkar/qwen3.8-minecraft) | A 3D browser game written by an AI running on a MacBook |
| [Universe website](https://github.com/VikramjitSarkar/qwen3.8-universe) | An interactive space website written by an AI running offline |
| [My website](https://vikramjitsarkar.github.io) | All my local AI tests and results |

**What I work with:** llama.cpp, MLX, LM Studio, OpenCode, ComfyUI, Python, Rust, Flutter, iOS, Android, Next.js and Firebase.

## Contact

- Collabs and business: thevikeffect@gmail.com

---

### Credits

<sub>V AI is fine-tuned from [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) by the Qwen team (Apache 2.0). Vikram-MTP is made from the MTP layer of the same model, using [Unsloth's GGUF files](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF). Both run on [llama.cpp](https://github.com/ggml-org/llama.cpp). Some training tasks come from [MBPP](https://huggingface.co/datasets/google-research-datasets/mbpp) (CC BY 4.0). The block world game and the universe website were written by Qwen 3.8 27B.</sub>
