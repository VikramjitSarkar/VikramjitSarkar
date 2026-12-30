<div align="center">

<a href="https://huggingface.co/bikramjitsarkar/V-AI-35B-A3B"><img src="assets/v-ai-banner.png" alt="V AI: a fast coding AI that runs on your own PC. 35B model, 1M token context, reads images." width="100%"/></a>

# Vikramjit Sarkar

**I created V Studio, a free app that makes apps with AI on your own computer, and V AI, the coding AI that works inside it.**

I am Bikramjit Sarkar, and people know me as Vikramjit. I am a software developer. I build AI models, apps, games and software.

[![Get V Studio](https://img.shields.io/badge/Get%20V%20Studio-Free-FFD21F?style=for-the-badge&logoColor=black)](https://myvstudio.xyz/download.html)
[![Download V AI](https://img.shields.io/badge/Download-V%20AI-00907a?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/bikramjitsarkar/V-AI-35B-A3B-GGUF)
[![Download V AI Lite](assets/badge-v-ai-lite.svg)](https://huggingface.co/bikramjitsarkar/V-AI-Lite-Qwen4-35B-A3B-2bit-GGUF)
[![Download Vikram-MTP](https://img.shields.io/badge/Download-Vikram--MTP-257de0?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/bikramjitsarkar/Qwen4-35B-A3B-Vikram-MTP-16GB-GGUF)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/vikramjit)

[V Studio](https://myvstudio.xyz) · [YouTube](https://www.youtube.com/@IamVikramjit) · [Website](https://vikramjitsarkar.github.io) · [Hugging Face](https://huggingface.co/bikramjitsarkar) · [X](https://x.com/VikramjitSarkar) · [Instagram](https://www.instagram.com/iam.vikramjit/)

</div>

## V Studio (new)

<a href="https://myvstudio.xyz"><img src="assets/v-studio.png" alt="V Studio. Make apps with AI on your own computer." width="100%"/></a>

**I proudly present V Studio, a tool for all your vibe coding needs, where your local AI finally works the way it is supposed to.**

Say what you want, and V Studio builds it. A website, a phone app, a game, a tool or a document. The AI runs on your own computer. It builds in its own folder, opens what it made, checks it and fixes what is wrong.

- **Free.** No account, no daily limit and no monthly bill.
- **Runs every V AI.** V AI Mini, Lite, 4-bit and 8-bit. V Studio looks at your computer and picks the one that fits.
- **Runs other AI models too.** Qwen, Gemma, Mistral, Llama, DeepSeek and more open models, straight from Hugging Face.
- **Private.** Your chats and files stay on your computer.
- **It asks first.** Commands that install, delete or change something important wait for your yes.

<img src="assets/v-studio-at-work.png" alt="V Studio with V AI Lite: it looks at the page it made and corrects a title that was too wide" width="100%"/>

**[Download for Mac](https://github.com/VikramjitSarkar/vstudio/releases/latest/download/V-Studio-Mac.dmg)** (Apple chip, macOS 13 or newer) · **[Download for Windows](https://github.com/VikramjitSarkar/vstudio/releases/latest/download/V-Studio-Windows.exe)** (Windows 11, 64-bit)

[Website](https://myvstudio.xyz) · [GitHub page](https://github.com/VikramjitSarkar/vstudio)

The Windows version is brand new. Windows may show "Windows protected your PC", because the installer has no paid certificate yet: choose **More info**, then **Run anyway**. Linux is coming.

## V AI

V AI is my coding model. It runs on your own PC, so there is no account, no monthly fee, and your code stays on your machine.

- **Made for coding.** Trained on coding and bug-fixing problems that a model gets right only some of the time.
- **Works with your tools.** Coding agents, web, browser and file tasks.
- **Reads images.** Send it a screenshot, a design or a photo.
- **Free to use.** Apache 2.0, for personal and commercial work.

### The V AI family

| Model | Best for | Download |
|---|---|:---:|
| [**V AI Lite**](https://huggingface.co/bikramjitsarkar/V-AI-Lite-Qwen4-35B-A3B-2bit-GGUF) (new) | Speed and size together | 17.9 GB |
| [**V AI Mini**](https://huggingface.co/bikramjitsarkar/V-AI-Mini-Qwen4-35B-A3B-2bit-GGUF) (new) | The smallest download | 15.0 GB |
| [**V AI 4-bit and 8-bit**](https://huggingface.co/bikramjitsarkar/V-AI-35B-A3B-GGUF) | Fixing bugs, closest to the full model | from 32.7 GB |
| [**V AI full model**](https://huggingface.co/bikramjitsarkar/V-AI-35B-A3B) | Training it further, or making your own files | full size |

### How I trained V AI

1. **I looked for hard tasks.** I used coding and bug-fixing tasks that the base model solved only 1 to 3 times out of 4.
2. **I checked every example.** 474 examples went into the training, and only answers that passed the tests were used.
3. **I trained it at home,** on one PC, and then ran the same tests on V AI and its base model.

### V AI Lite and V AI Mini: a 2-bit, BitNet-style hybrid

BitNet models use only three values for a weight: −1, 0 and +1. That is called **ternary**. I trained V AI's 10,240 small experts that way first. Then I added a fourth value, **+2**. All four still fit in **2 bits**, and the model stays closer to the original. So V AI Lite and Mini are trained hybrids: ternary, plus one more value.

<img src="assets/v-ai-two-bit.png" alt="How a weight becomes 2-bit in V AI Lite: the ternary values -1, 0 and +1, plus a fourth value, +2" width="100%"/>

- **The teacher was V AI itself.** Each expert practised until it gave nearly the same answers with only 2 bits. It took 7 hours for all 40 layers.
- **It stayed close.** V AI Lite picks the same next word as V AI 4-bit 91.3% of the time. Plain ternary without training was at 85.3%.
- **It is good at coding.** V AI Lite solved 128 of 160 coding tasks and V AI Mini 127. The base model solved 122.
- **It is fast.** On the same card, V AI Lite reads long prompts 6 times faster than V AI 4-bit and writes code 1.5 times faster in my speed test.

[How it was trained, step by step](https://huggingface.co/bikramjitsarkar/V-AI-Lite-Qwen4-35B-A3B-2bit-GGUF#how-v-ai-lite-was-trained-and-made-small)

### Made by V AI

Each one came from a single prompt, on the first try, with no edits.

| Space game | 3D floating island | Budget app |
|:---:|:---:|:---:|
| <img src="assets/demo-game.png" alt="Star Courier, a space arcade game made by V AI"/> | <img src="assets/demo-island.png" alt="A 3D floating island at sunset made by V AI"/> | <img src="assets/demo-budget.png" alt="A budget app with charts made by V AI"/> |
| 35 seconds | 47 seconds | 47 seconds |

### Test results, V AI 4-bit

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

On a Mac or Windows 11, the easy way is [V Studio](https://myvstudio.xyz): no commands needed. To run V AI yourself, on any computer:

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

<sub>V AI, V AI Lite and V AI Mini are fine-tuned from [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) by the Qwen team (Apache 2.0). Vikram-MTP is made from the MTP layer of the same model, using [Unsloth's GGUF files](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF). They all run on [llama.cpp](https://github.com/ggml-org/llama.cpp). Some training tasks come from [MBPP](https://huggingface.co/datasets/google-research-datasets/mbpp) (CC BY 4.0). The 2-bit idea comes from Microsoft's BitNet research. The block world game and the universe website were written by Qwen 3.8 27B.</sub>
