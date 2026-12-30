# pukana
An experimental closed-loop activation steering harness in Rust (candle) where one local LLM governs another in real time—complete with live residual-stream telemetry and a reactive ASCII face.


> **Closed-loop activation steering harness for local LLMs in Rust (`candle-mi`), featuring dual-model governance and a real-time reactive terminal UI.**

PŪKANA lets you inject concept vectors directly into a language model's residual stream during token generation, observe its internal state live via mechanistic interpretability probes, and close the loop—either via its own per-token telemetry or an asynchronous secondary **Governor Model** running on CPU or a second GPU.

---

## Features

* **Real-Time Residual Stream Telemetry (`ratatui` TUI):**
  * **SURE:** Top-1 token probability (model confidence).
  * **DRIFT:** Cosine distance between early and late logit-lens projections.
  * **CONCEPT:** Dot-product alignment with the active steering vector.
  * **ALPHA:** Live steering intervention strength (`0.0 – 3.0`), with automatic drift-brake protection.
  * **Reactive ASCII Face:** Visualizes the model's internal state at a glance as tokens stream.
* **Dual-Model Governance (Asymmetric GPU + CPU/GPU):**
  * Run a fast **Target Model** on your primary GPU (`--target-device cuda:0`) while a lightweight **Governor Model** (`--governor-device cpu` or `cuda:1`) reads windowed telemetry (`--gov-stride 8`) and dynamically adjusts steering `ALPHA` without blocking GPU decode speed.
  * Includes automatic single-model fallback if no governor model is specified.
* **Hot-Swappable Steering Vectors (`./vectors/`):**
  * Drop `.bin` steering vectors into `./vectors/` and cycle through them live during a session with `Tab`.
* **Interactive & Automated A/B Benchmarking (`./prompts.txt`):**
  * Type custom prompts directly in the TUI (`/`), run sequential test sweeps (`b`), or execute automated **A/B Delta Benchmarks** (`B`) comparing unsteered baseline runs against governed runs.
* **Structured Session Logging (`./logs/`):**
  * Automatically exports per-token telemetry and governor events to `.jsonl` alongside human-readable Markdown A/B comparison summaries (`ab_summary_*.md`).

---

## Quick Start

### Prerequisites
* **Rust** (1.91+ / Edition 2024)
* **NVIDIA GPU + CUDA Toolkit** (for GPU target inference via `candle`)
* Steering vector `.bin` file(s) placed in `./vectors/`

### Build & Run
```bash
# Build with CUDA support
cargo build --release --features cuda

# Single-model mode (Target on GPU, closed-loop self-steering)
cargo run --release --features cuda -- --target-device cuda:0

# Dual-model mode (Target on GPU, Governor on CPU)
cargo run --release --features cuda -- \
  --target-device cuda:0 \
  --governor-device cpu \
  --gov-stride 8
```

---

## TUI Controls

| Key | Action |
| :--- | :--- |
| `/` or `Enter` | Enter **Editing Mode** to type a custom prompt (`Enter` to run, `Esc` to cancel) |
| `Tab` | Cycle through available `.bin` steering vectors in `./vectors/` |
| `b` | Run all prompts in `./prompts.txt` sequentially |
| `B` | Run **A/B Benchmark** (runs each prompt in `./prompts.txt` unsteered vs. governed) |
| `F1` | Toggle steering bypass (`ALPHA = 0.0`) |
| `F5` | Toggle automatic drift-brake protection |
| `q` / `Esc` | Abort active batch or quit |

---

## Directory Layout

```text
pukana/
├── src/               # Inference loop, governor contract, and ratatui dashboard
├── vectors/           # Drop .bin steering vectors here (hot-swappable via Tab)
├── prompts.txt        # Auto-generated starter test suite (edit freely for batch runs)
└── logs/              # Output .jsonl telemetry logs and ab_summary_*.md reports
```

---

## Customizing Test Prompts & Logs

* **Starter Prompts (`./prompts.txt`):** Generated automatically on first launch with 20 coding, speculative, and tone-sensitive prompts. Edit this file (one prompt per line; `#` lines are ignored) to customize what `b` and `B` execute.
* **A/B Reports (`./logs/ab_summary_<timestamp>.md`):** Generated automatically after pressing `B`, summarizing `Δ Mean SURE`, `Δ Mean DRIFT`, `Δ Peak DRIFT`, `Δ Mean CONCEPT`, and side-by-side outputs between baseline and governed passes.


