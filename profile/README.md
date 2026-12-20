<div align="center">
  <img src="https://raw.githubusercontent.com/kleinbem-dev/.github/main/profile/assets/logo.png" width="84" height="84" alt="kleinbem.dev logo" style="border-radius: 18px;" />
  <h1>kleinbem.dev</h1>
  <p><strong>Reproducible Systems · Local AI Execution · Developer Tooling</strong></p>

  <p>
    <a href="https://kleinbem.dev"><img src="https://img.shields.io/badge/website-kleinbem.dev-2563eb?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
    <a href="https://github.com/kleinbem"><img src="https://img.shields.io/badge/maintainer-@kleinbem-059669?style=for-the-badge&logo=github&logoColor=white" alt="Maintainer" /></a>
    <a href="https://www.youtube.com/@kleinbem-dev"><img src="https://img.shields.io/badge/YouTube-@kleinbem--dev-dc2626?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" /></a>
    <a href="https://huggingface.co/kleinbem"><img src="https://img.shields.io/badge/Hugging%20Face-kleinbem-f59e0b?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
    <a href="https://nixos.org"><img src="https://img.shields.io/badge/ecosystem-NixOS-5277C3?style=for-the-badge&logo=nixos&logoColor=white" alt="NixOS" /></a>
  </p>
</div>

---

### 🌟 About

**kleinbem.dev** houses production-grade, open-source software tools and runtime platforms developed by [Martin Kleinberger (`@kleinbem`)](https://github.com/kleinbem). Each project originated from real-world declarative infrastructure, local AI orchestration, or developer workflows, engineered into reusable open-source tools.

---

### 🧠 Local AI, Edge Inference & Open Benchmarks (under [`@kleinbem`](https://github.com/kleinbem))

Core local-inference engines, benchmarks, and Mesh-LLM tooling maintained under Martin's personal account as a maintainer of **[Mesh-LLM](https://github.com/Mesh-LLM/mesh-llm)** and **[NixOS/nixpkgs](https://github.com/NixOS/nixpkgs)** packages, alongside upstream contributions to **[Skippy](https://github.com/Mesh-LLM/skippy)** and **[llama.cpp](https://github.com/ggml-org/llama.cpp)**:

| Project | Tech Stack | Highlights |
| :--- | :--- | :--- |
| **[`layerstream-plugin`](https://github.com/kleinbem/layerstream-plugin)** | Rust · C++ · CUDA · Vulkan · Metal | **Out-of-core GGUF layer-streaming engine & Mesh-LLM v3 plugin** on stock `llama.cpp` — unlocks 8 GB GPUs for 14B–32B dense & 30B MoE open-weight models with 0 MB idle VRAM and `J/tok` power telemetry ([Blog Post](https://www.kleinbem.dev/blog/layerstream-orin-nano-benchmarks) · [Orin Nano Benchmark Space](https://huggingface.co/spaces/kleinbem/layerstream-benchmarks)). |
| **[`mesh-distill-plugin`](https://github.com/kleinbem/mesh-distill-plugin)** | Rust · Mesh-LLM v3 · QLoRA/DPO · SQLite | **Idle-GPU post-training & MoA distillation plugin (`model-trainer.v1`).** Instant `SIGKILL` VRAM preemption, deterministic SQLite/jq execution verifier, and Go/No-Go anti-regression gate ([Blog Post](https://www.kleinbem.dev/blog/mesh-distill-plugin-orin-nano) · [HF Model](https://huggingface.co/kleinbem/Qwen3-4B-MoA-Distill-GGUF) · [Dataset](https://huggingface.co/datasets/kleinbem/mesh-moa-distill-v0)). |
| **[`hf-bench`](https://github.com/kleinbem/hf-bench)** | Nix · Python · Svelte 5 | **Reproducible edge quantization & `J/tok` electricity-cost telemetry.** `imatrix` quantization, exact FP16 KL-divergence, and Jetson Orin Nano INA3221 power measurements ([Edge Pareto Space](https://huggingface.co/spaces/kleinbem/edge-llm-pareto)). |
| **[`asr-to-tool-bench`](https://github.com/kleinbem/asr-to-tool-bench)** | Python · Nix · OpenAI API | **Open voice-to-tool benchmark.** 36 paired clean vs. noisy Whisper/`buzz` ASR scenarios measuring local LLM tool-calling reliability ([HF Space](https://huggingface.co/spaces/kleinbem/asr-to-tool-bench)). |
| **[`mesh-dev-plugin`](https://github.com/kleinbem/mesh-dev-plugin)** | Rust · Mesh-LLM v3 | **Zero-GPU Mesh-LLM resilience & fault-injection harness** (`< 5 MB` RSS) with live observation and OpenAI exchange inspection. |
| **[`meet-cue`](https://github.com/kleinbem/meet-cue)** | Rust · PipeWire · Whisper · Mesh-LLM | **100% local Linux meeting copilot.** Dual-channel PipeWire capture, CPU Whisper STT, and streaming Mesh-LLM cues. |

---

### 📦 Standalone Products & Infrastructure Tools (`@kleinbem-dev`)

| Project | Tech Stack | Highlights |
| :--- | :--- | :--- |
| **[`cadre`](https://github.com/kleinbem-dev/cadre)** | Nix · Python · Ollama · Mesh-LLM | **Private AI teammates on your own compute.** Autonomous developer agents running on local hardware inference via Goose and custom execution runtimes. |
| **[`revue`](https://github.com/kleinbem-dev/revue)** | Rust · Svelte · Tailwind · Ollama | **Nix-native AI PR code review engine.** Automated code reviewer with smart multi-tier model fallback (Ollama, Claude, Gemini) and Forgejo/GitHub support. |
| **[`coderabbit-steward`](https://github.com/kleinbem-dev/coderabbit-steward)** | Rust · Svelte · GitHub API | **Budget tracker, scheduler & findings steward** for CodeRabbit OSS reviews across multi-repo fleets. |
| **[`attic-ui`](https://github.com/kleinbem-dev/attic-ui)** | SvelteKit · TypeScript · Tailwind | **Modern web interface & store inspector for Attic.** Next-generation management portal for self-hosted Nix binary caches. |
| **[`nix-gantry`](https://github.com/kleinbem-dev/nix-gantry)** | NixOS · systemd-nspawn · Bash | **Zero-eval atomic container deployment.** Builds containers once in CI; target hosts fetch manifests and swap them atomically without local evaluation. |
| **[`nix-detour`](https://github.com/kleinbem-dev/nix-detour)** | Nix · Svelte · Nixpkgs | **Surgical Nixpkgs package detention.** Safely hold back broken packages from `nixos-unstable` or inject open PR fixes until upstream merges. |
| **[`nix-surveyor`](https://github.com/kleinbem-dev/nix-surveyor)** | Python · Nix · NixOS | **NixOS flake architecture & blast-radius mapper.** Generates option indexes, import maps, exact module reverse dependencies, change-impact reports, and convention lints. |
| **[`foyer`](https://github.com/kleinbem-dev/foyer)** | SvelteKit · Tailwind · NixOS | **Next-gen homelab portal & service launchpad.** Lightweight, reactive application dashboard for multi-node self-hosted platforms. |

---

### 🏗 Architecture & Ecosystem

```mermaid
flowchart TD
    subgraph AI["🤖 Local AI, Edge Inference & Agents"]
        L["layerstream-plugin<br/><i>Out-of-core GGUF engine</i>"]
        M["mesh-distill-plugin<br/><i>Idle-GPU post-training</i>"]
        C["cadre<br/><i>Local compute agents</i>"]
        R["revue<br/><i>AI PR review engine</i>"]
        S["coderabbit-steward<br/><i>Review coverage & scheduler</i>"]
    end

    subgraph Platform["⚡ Platform & Delivery"]
        G["nix-gantry<br/><i>Atomic container swap</i>"]
        D["nix-detour<br/><i>Upstream package safety</i>"]
        V["nix-surveyor<br/><i>Flake blast-radius mapper</i>"]
        A["attic-ui<br/><i>Binary cache management</i>"]
    end

    subgraph Experience["🖥 Experience & Homelab"]
        F["foyer<br/><i>Service portal & dashboard</i>"]
    end

    AI --> Platform
    Platform --> Experience
```

---

### 📐 Engineering Values

- **Reproducibility First:** Built strictly on declarative infrastructure (Nix Flakes, OpenTofu, hermetic builds).
- **Local-First & Privacy-Conscious:** AI tools engineered for local, hardware-accelerated compute (CUDA, ROCm, Vulkan, Apple Silicon, Jetson).
- **High Performance:** Core systems and runtimes implemented in Rust; interfaces crafted with modern Svelte 5 / SvelteKit for near-instant reactivity.
- **Strict Quality Control:** Every repo runs declarative branch protection, sign-off rules, CodeRabbit automated reviews, and CI test pipelines.

---

### 🔗 Connect & Services

- **Founder & Maintainer:** [@kleinbem](https://github.com/kleinbem) (`Mesh-LLM` & `NixOS/nixpkgs` maintainer)
- **Website & Technical Writing:** [kleinbem.dev](https://www.kleinbem.dev) · [kleinbem.dev/blog](https://www.kleinbem.dev/blog)
- **YouTube Demos & Benchmarks:** [youtube.com/@kleinbem-dev](https://www.youtube.com/@kleinbem-dev)
- **Hugging Face Models & Datasets:** [huggingface.co/kleinbem](https://huggingface.co/kleinbem)
- **Inquiries:** `martin.kleinberger@kleinbem.dev`
