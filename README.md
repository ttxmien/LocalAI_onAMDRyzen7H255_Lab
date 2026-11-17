<div align="center">
  <a href="README.md"><b>English</b></a> | 
  <a href="README.vi.md"><b>Tiếng Việt</b></a>
</div>

---

# 🧠 Local AI Lab — AMD Ryzen 7 H 255 / 32GB RAM / Radeon 780M

> A practical AI Engineering playground for Local LLMs, RAG systems, AI Agents, and developer productivity workflows running entirely offline on consumer AMD hardware.

![Hardware](https://img.shields.io/badge/Hardware-ThinkBook_14_G8%2B_(21VR)-blue?style=flat-square)
![CPU](https://img.shields.io/badge/CPU-Ryzen_7_H_255-red?style=flat-square)
![GPU](https://img.shields.io/badge/iGPU-Radeon_780M_(Vulkan)-orange?style=flat-square)
![RAM](https://img.shields.io/badge/RAM-32GB_LPDDR5x_7500MT%2Fs-green?style=flat-square)

This repository documents a structured learning roadmap, hardware tuning scripts, benchmark results, and hands-on projects for **Local LLM & Applied AI Engineering**, specifically tailored for **Lenovo ThinkBook 14 G8+ (21VR)**:

| Component | Specification | AI Workload Role |
| :--- | :--- | :--- |
| **CPU** | AMD Ryzen 7 H 255 (8C / 16T, Zen 4) | Preprocessing, chunking, orchestration, and hybrid fallback |
| **RAM** | 32GB LPDDR5x 7500 MT/s | High-bandwidth Shared Unified Memory (supports up to 30B MoE models) |
| **GPU** | AMD Radeon 780M (RDNA 3, 12 CUs) | Primary inference engine via Vulkan backend (`100% GPU` offload) |
| **Storage** | 1TB NVMe SSD | Fast model weight loading (GGUF) and local Vector DB persistence |
| **OS** | Windows 11 Pro | Native Ollama + Vulkan / WSL2 development environment |

---

## 🎯 Objectives

Build foundational knowledge and practical engineering skills to run a multi-purpose local AI assistant completely offline—supporting software development, algorithmic problem-solving, game prototyping, technical analysis, and workflow automation:

- **LLM Internals:** Understand Transformers, quantization (`Q4_K_M`, `Q8_0`), KV cache, and memory-bandwidth bottlenecks on integrated GPUs.
- **AMD Inference Tuning:** Configure Vulkan acceleration, Flash Attention, and BIOS UMA Frame Buffer settings for Radeon 780M.
- **IDE Integration:** Run a free, offline coding assistant inside VS Code for code generation, refactoring, debugging, and low-latency autocomplete.
- **Algorithmic & Learning Coach:** Design specialized system prompts, few-shot workflows, and RAG notes to practice LeetCode/algorithms with step-by-step hints, complexity analysis, and edge-case reviews.
- **Game & Creative Prototyping:** Use local models to brainstorm gameplay mechanics, structure game loops/physics, and iterate on web/3D game prototypes.
- **Offline Knowledge & Analysis (RAG):** Query personal notes, technical PDFs, specs, and logs with source-grounded answers.
- **Tool-Using AI Agents:** Build agents with Function Calling, ReAct loops, and MCP to execute scripts, inspect files/logs, and automate multi-step workflows.

---

## 🏗️ End-State Architecture

```text
                       ┌─────────────────────────┐
                       │         VS Code         │
                       │ Continue / Cline / Roo  │
                       └────────────┬────────────┘
                                    │ OpenAI-Compatible API
                                    ▼
                       ┌─────────────────────────┐
                       │     Ollama (Vulkan)     │
                       │ Qwen2.5 / Gemma3 / Qwen3│
                       └────────────┬────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         │                          │                          │
         ▼                          ▼                          ▼
┌─────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│ Coding Assistant│       │  Local RAG Base  │       │    Tool-Using    │
│                 │       │ (ChromaDB/FAISS) │       │     AI Agent     │
└────────┬────────┘       └────────┬─────────┘       └────────┬─────────┘
         │                         │                          │
         ▼                         ▼                          ▼
 • Code Generation         • Personal Notes & PDFs      • Tool Calling & MCP
 • Refactoring             • Technical Specs & Docs     • File & Log Inspection
 • Tests                   • Source-Grounded Q&A        • Workflow Automation
```

---

## 🗺️ Learning Roadmap

| Phase | Directory | Core Theory | Hands-On Labs | Key Deliverables | Timeline |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phase 1**<br>Foundations | `01-foundations/` | Transformers, Tokenization, Quantization (GGUF), KV Cache, Memory Bandwidth, Dense vs. MoE | Calculate RAM/VRAM footprints, compare `Q4_K_M` vs. `Q8_0`, analyze theoretical throughput on 780M | Quantization Cheat Sheet & Memory Calculator | Days 1–2 |
| **Phase 2**<br>AMD Inference | `02-setup-vulkan/` | Inference Engines (`llama.cpp`, Ollama, LM Studio), Vulkan vs. ROCm, UMA Architecture | Install Ollama & LM Studio, tune BIOS UMA buffer, benchmark 7B, 14B, and 30B-A3B models | Stable Vulkan-accelerated inference setup | Days 3–4 |
| **Phase 3**<br>APIs & Coding | `03-api-and-coding/` | OpenAI REST API, Streaming, System Prompts, Temperature, Context Length (`num_ctx`) | Build Python streaming clients, configure Continue/Cline in VS Code for chat & autocomplete | Offline Local Coding & Study Assistant | Days 5–7 |
| **Phase 4**<br>Local RAG | `04-rag-local/` | Embeddings, ChromaDB, FAISS, Chunking Strategies, Hybrid Search (BM25 + Vector) | Ingest PDFs, Markdown notes, and technical docs to build a citation-backed Q&A assistant | Offline Knowledge & Analysis RAG System | Days 8–11 |
| **Phase 5**<br>AI Agents | `05-agents-devops/` | Function Calling, Tool Use, ReAct Loop, Structured Outputs (JSON Schema), MCP | Build tool-using agents to inspect files/logs, run safe verification scripts, and automate tasks | Multi-Purpose Local AI Agent | Days 12–15 |

---

## 📁 Repository Structure

```text
LocalAI_onAMDRyzen7H255_Lab/
├── LICENSE
├── README.md
├── README.vi.md
├── requirements.txt
├── .gitignore
├── docs/                       # Hardware tuning notes & architecture documentation
├── scripts/                    # PowerShell setup & hardware verification scripts
├── 01-foundations/             # Theory notes, quantization exercises & memory scripts
├── 02-setup-vulkan/            # Ollama/LM Studio setup & benchmark scripts
├── 03-api-and-coding/          # OpenAI-compatible Python client & VS Code configs
├── 04-rag-local/               # Embedding pipeline, ChromaDB/FAISS & ingestion labs
├── 05-agents-devops/           # Tool schemas, ReAct/MCP workflows & agent scripts
├── benchmarks/                 # Performance logs across models and updates
└── playground/                 # Scratchpad experiments, LeetCode prompts & game demos
```

---

## 🚀 Quick Start

### 1. Clone & Setup Python Environment

```powershell
git clone https://github.com/ttxmien/LocalAI_onAMDRyzen7H255_Lab.git
cd LocalAI_onAMDRyzen7H255_Lab

python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
```

### 2. Install Ollama & Pull Recommended Models

```powershell
winget install Ollama.Ollama
winget list --id Ollama.Ollama

# Pull core models optimized for 32GB Unified Memory
ollama pull qwen2.5-coder:14b              # Primary coding, game dev & agent model (~9.0 GB)
ollama pull qwen2.5-coder:7b               # Autocomplete độ chính xác cao trong IDE (~4.7 GB)
ollama pull gemma3:12b                     # General Q&A, Vietnamese & analysis (~8.1 GB)
ollama pull qwen3:30b-a3b                  # High-intelligence MoE model (~18.5 GB)
ollama pull nomic-embed-text               # Local embedding model for RAG (~274 MB)
```

### 3. Configure AMD Vulkan Environment

Run PowerShell as **Administrator** to set Vulkan and KV Cache optimization flags (`OLLAMA_VULKAN=1`, `OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0`):

```powershell
.\scripts\setup_amd_env.ps1
```

*(Restart Ollama from the system tray after running the script, then verify GPU offload with `ollama ps` while generating a response and check `%LOCALAPPDATA%\Ollama\server.log` to confirm Vulkan initialization).*

---

## ⚙️ AMD Radeon 780M Optimization Guide

- **BIOS Tuning:** Enter BIOS (`F2` at boot) $\rightarrow$ `Configuration` $\rightarrow$ Set **UMA Frame Buffer Size** to `Auto` for flexible memory allocation when running large models like `30B-A3B` (~19 GB), or `8G` when working primarily with models $\le$ 14B.
- **Power Mode:** Press `Fn + Q` to switch the ThinkBook to **Performance Mode** during heavy inference or benchmarking.
- **Verify Vulkan & GPU Offload:**

```powershell
vulkaninfo --summary   # Confirm AMD Radeon 780M Vulkan support
ollama ps              # Confirm PROCESSOR shows "100% GPU"
```

---

## 🤖 Recommended Model Matrix (32GB RAM Sweet Spot)

| Use Case | Model | Quantization | Est. Memory | Why It Fits This Hardware |
| :--- | :--- | :--- | :--- | :--- |
| **Coding, Game Dev & Agents** | `qwen2.5-coder:14b` | `Q4_K_M` | ~9.5 GB | Best balance of code accuracy, debugging, and inference speed |
| **IDE Autocomplete** | `qwen2.5-coder:7b-instruct-q8_0` | `Q8_0` | ~8.2 GB | Near-lossless precision with sub-second inline completion latency |
| **Multilingual / VN Chat** | `gemma3:12b` | `Q4_K_M` | ~8.5 GB | Natural Vietnamese phrasing and strong summarization/analysis quality |
| **LeetCode & Deep Reasoning** | `qwen3:14b` / `deepseek-r1:14b` | `Q4_K_M` | ~9.2 GB | Step-by-step chain-of-thought for algorithms, edge cases, and math |
| **Max Intelligence (MoE)** | `qwen3:30b-a3b` | `Q4_K_M` | ~19.0 GB | 30B total parameters (fits in 32GB RAM) with only 3B active per token |
| **RAG Embeddings** | `nomic-embed-text` | `F16` | ~0.3 GB | Fast, accurate semantic embeddings for local document retrieval |

---

## 📊 Benchmark Results

> *Measured on Windows 11 Pro (Performance Mode `Fn+Q`, `OLLAMA_VULKAN=1`, `num_ctx=8192`). Update with actual run numbers.*

| Model | Quant | Context | Peak RAM | Prompt Eval (t/s) | Generation (t/s) | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `qwen2.5-coder:7b` | `Q8_0` | 8192 | ~8.5 GB | *TBD* | *TBD* | IDE autocomplete |
| `qwen2.5-coder:14b` | `Q4_K_M` | 8192 | ~9.8 GB | *TBD* | *TBD* | Primary coding & agent |
| `gemma3:12b` | `Q4_K_M` | 8192 | ~8.8 GB | *TBD* | *TBD* | General Q&A & analysis |
| `qwen3:14b` | `Q4_K_M` | 8192 | ~9.6 GB | *TBD* | *TBD* | Algorithm & logic reasoning |
| `qwen3:30b-a3b` | `Q4_K_M` | 8192 | ~19.2 GB | *TBD* | *TBD* | MoE throughput test |
---

## 🛠️ Practical Use Cases & Capstone Projects

1. **Local Coding Assistant:** Offline VS Code assistant (Continue/Cline) for code explanation, refactoring, commit messages, and unit tests.
2. **LeetCode & Algorithm Coach:** Guided problem-solving assistant that provides progressive hints, time/space complexity analysis, and edge-case checks without spoiling the full solution immediately.
3. **Game Prototyping Copilot:** Interactive assistant for designing game mechanics, state machines, physics/collision logic, and rapid 2D/3D browser game prototypes.
4. **Offline Knowledge & Analysis (RAG):** Source-cited Q&A and document synthesis over PDFs, Markdown notes, and technical specs using ChromaDB + `nomic-embed-text`.
5. **Log & Diagnostic Analyzer:** Automated summarization and root-cause triage over application logs, build failures, or system telemetry.
6. **Tool-Using Local Agent:** Function-calling / MCP agent capable of reading local files, executing safe verification scripts, and automating repetitive workflows.

---

## 📚 Selected Learning Resources

- **LLM Foundations:** *Hands-On Large Language Models* (Alammar & Grootendorst), *Build a Large Language Model (From Scratch)* (Raschka), Stanford CS25.
- **RAG & Retrieval:** ChromaDB docs, FAISS Wiki, LlamaIndex & LangChain retrieval guides (Chunking, Hybrid Search, Re-ranking).
- **Agents & Protocols:** Anthropic's *Building Effective Agents*, OpenAI Function Calling docs, Model Context Protocol (MCP) specification.
- **Inference Runtimes:** `llama.cpp`, Ollama, LM Studio, ONNX Runtime / DirectML.

---

## ✅ Progress Tracker

- [ ] **Phase 1 — Foundations:** Complete theory notes, quantization cheat sheet, and memory calculator.
- [ ] **Phase 2 — Local Inference:** Configure Vulkan backend, tune BIOS UMA buffer, and record baseline benchmarks.
- [ ] **Phase 3 — API & Coding:** Build a streaming Python client and integrate Ollama into VS Code.
- [ ] **Phase 4 — Local RAG:** Build ChromaDB ingestion pipeline and offline Q&A / analysis assistant.
- [ ] **Phase 5 — AI Agents:** Implement Function Calling / MCP tools for multi-step analysis and workflow automation.