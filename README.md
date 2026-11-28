<div align="center">

# Hi, I'm `deus.exe` (`ffalcon3098-droid`)

**Building local-first AI engines, zero-dependency coding IDEs, and native desktop developer tools for ordinary consumer hardware.**

[![Website](https://img.shields.io/badge/Website-veliq.online-0ea5e9?style=flat-square&logo=googlechrome&logoColor=white)](https://veliq.online)
[![License](https://img.shields.io/badge/Open%20Source-Apache--2.0-22c55e?style=flat-square)](https://github.com/ffalcon3098-droid?tab=repositories)
[![Platform](https://img.shields.io/badge/Hardware-4--6%20GB%20VRAM%20·%20AMD%20Vulkan%20%26%20NVIDIA%20CUDA-6366f1?style=flat-square)](#the-pico-local-ai-ecosystem)

</div>

---

### What I Build

Most local AI tools assume a 24 GB RTX 4090 or fragile ROCm/C++ builds on Windows. My focus is squeezing frontier **30B MoE coding models**, **multimodal vision**, and **22B audio+video diffusion** onto everyday **4–6 GB VRAM** GPUs (verified live on an **AMD Radeon RX 5600 XT 6 GB via `ggml-vulkan`**, plus **NVIDIA CUDA 12.4 / Multi-GPU** and **Intel Arc Vulkan**) with **zero compilation** and **Apache-2.0** licensing.

---

### The Pico Local AI Ecosystem

| Project | What It Does | Stack & Highlights |
|---|---|---|
| **[PicoCode](https://github.com/ffalcon3098-droid/PicoCode)** | Local **30B MoE Coding LLMs** (`Qwen3-Coder-30B-A3B`, `Inkling 2 Mini Vision`, `Qwen2.5-Coder-7B`) + **Claude-Code-style 24-bit Terminal Agent (`.\agent.cmd`)** & OpenAI API | One-click Windows setup (`llama.cpp` Vulkan / CUDA 12.4 + multi-GPU & legacy fallback), Adaptive Hybrid MoE (`--n-cpu-moe`), `--load-mode none`, `ngram-mod`, 100% KV-cache preservation |
| **[PicoStudio](https://github.com/ffalcon3098-droid/PicoStudio)** | **Zero-pip-dependency** 3-pane Local AI IDE (`127.0.0.1:7900`) unifying Coding Agent v3, Side-by-Side Diff Review, Terminal Pro & Video Studio | Pure Python 3.10+ stdlib · 16-step AST/Git Coding Agent v3 · Split Diff & Multi-File Review · Multi-tab SSE Terminal + 1-click error auto-fix · 6 GB VRAM GPU Arbiter |
| **[localVid (PicoVid)](https://github.com/ffalcon3098-droid/localVid)** | Local **LTX-2.3 22B Audio+Video** (48 kHz stereo), **Wan 2.2 TI2V-5B** & **Z-Image-Turbo** on 4–6 GB GPUs | `stable-diffusion.cpp` Vulkan/CUDA · I2V & T2V · 2× Vulkan Real-ESRGAN Cinema HD (`1280×768 @ 32 fps`) · Multi-clip timeline |
| **[VELIQ](https://github.com/ffalcon3098-droid/veliq)** | Windows 10/11 multi-monitor desktop dock, **AI Agent Center** (Claude Code, Cursor, Codex, Gemini CLI, Antigravity), Local MCP server & Deep Vibe Mode | **Tauri 2 · Rust · React · TypeScript** · Native Windows performance · [veliq.online](https://veliq.online) |

---

### Live Screenshots (Captured on 6 GB AMD RX 5600 XT · Windows 11)

| PicoStudio 3-Pane Local AI IDE + Coding Agent v3 | PicoCode 24-bit Terminal Coding Agent (`.\agent.cmd`) |
|---|---|
| [![PicoStudio IDE](https://raw.githubusercontent.com/ffalcon3098-droid/PicoStudio/main/docs/assets/ide_coding_agent.png)](https://github.com/ffalcon3098-droid/PicoStudio) | [![PicoCode Terminal Agent](https://raw.githubusercontent.com/ffalcon3098-droid/PicoCode/main/docs/assets/terminal_agent_tui.png)](https://github.com/ffalcon3098-droid/PicoCode) |

| Side-by-Side Diff & Multi-File Review | Live 6 GB Vulkan Benchmark (`tok/s` & VRAM) |
|---|---|
| [![Side-by-Side Diff](https://raw.githubusercontent.com/ffalcon3098-droid/PicoStudio/main/docs/assets/ide_split_diff_review.png)](https://github.com/ffalcon3098-droid/PicoStudio) | [![Live Benchmark](https://raw.githubusercontent.com/ffalcon3098-droid/PicoCode/main/docs/assets/terminal_live_bench.png)](https://github.com/ffalcon3098-droid/PicoCode) |

<details>
<summary><b>More Previews — LTX-2.3 22B Audio+Video Studio on 6 GB VRAM</b></summary>
<p align="center">
  <a href="https://github.com/ffalcon3098-droid/localVid">
    <img src="https://raw.githubusercontent.com/ffalcon3098-droid/localVid/main/docs/assets/ltx23_showcase_grid.jpg" alt="localVid LTX-2.3 22B Audio+Video Showcase on 6 GB RX 5600 XT" width="100%">
  </a>
</p>
</details>

---

### Core Stack

`Python (Zero-Dep Stdlib)` · `Rust` · `Tauri 2` · `TypeScript / React` · `llama.cpp` · `stable-diffusion.cpp` · `ggml-vulkan` · `NVIDIA CUDA 12.4` · `MCP` · `Windows PDH / Win32`

---

<div align="center">
  <sub>Feedback, GPU benchmarks (GTX 1650 / RTX 3050–4090 / Multi-GPU / RX 6600–7900 / Intel Arc), and PRs are always welcome across all repos.</sub>
</div>
