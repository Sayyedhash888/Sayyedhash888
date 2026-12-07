# Hashir Sayed (`Sayyedhash888`)

Applied AI Engineer & Data Science Student building multi-agent developer infrastructure, Model Context Protocol (MCP) bridges, and token-efficient Small Language Model (SLM) pipelines.

---

## Focus Areas

- **Agentic Developer Tooling:** Multi-harness orchestration, MCP servers, and live browser-to-agent debugging bridges.
- **Context & Token Optimization:** Append-only immutable history compression, PII redaction, and low-latency caching.
- **Small Language Models (SLMs):** QLoRA fine-tuning, GGUF quantization, and CPU-constrained local code synthesis.
- **Full-Stack Edge Systems:** Cloudflare Workers, Durable Objects, Next.js, TypeScript, and Python.

---

## Featured Projects

### 📌 SiteNote
**Collaborative Website Review Notebook & Live MCP Bridge**  
🔗 [sitenote.dpdns.org](https://sitenote.dpdns.org)

An open-source visual feedback and debugging workspace built for developers, clients, and AI coding agents.
- **Dual Modes:** **Zephyr** (client review mode) and **Slate** (solo Flight Deck workspace).
- **Canvas & DOM Anchoring:** Freeform `tldraw`-style canvas annotations paired with live DOM-anchored markers.
- **Agent-Native MCP Integration:** Standalone MCP server (`sitenote-mcp.cjs`) and cross-platform local bridges (Windows/macOS) that pipe visual UI feedback directly into AI coding harnesses.
- **Edge Architecture:** Built with Next.js, TypeScript, IndexedDB, Clerk Auth, and Cloudflare Workers / Durable Objects (SQLite).

---

### ⚡ HIM+ & HIM+ Code
**Open-Source Multi-Agent IDE & BYOK VS Code Extension**

An AI-first development environment and VS Code extension designed to unify multiple agent harnesses without vendor lock-in.
- **Multi-Harness Orchestration:** Unified interface supporting Hermes Agent, DeepSeek Harness, OpenCode, Cline, and Freebuff.
- **Append-Only Context Compression:** Immutable compressed history blocks that drastically cut token burn across long multi-turn coding sessions.
- **Local + Cloud BYOK:** Built-in Bring-Your-Own-Key routing and local Fill-in-the-Middle (FIM) autocomplete via Ollama.

---

### 🧹 Memory Janitor Agent
**BYOK Multi-Agent Context Gateway & Security Filter**  
🔗 [janitorai-beta.vercel.app](https://janitorai-beta.vercel.app)

A middleware pipeline that sanitizes, structures, and compresses conversation history before downstream LLM inference.
- **Context Compression:** Achieves 85%–90% token reduction while preserving task state.
- **Security & Control:** Real-time PII redaction, prompt injection safeguards, and Human-in-the-Loop (HITL) approval gates.

---

### 🧬 Harmonic (`HC`)
**English-Like Educational Domain-Specific Language**  
🔗 [sayyedhash888.github.io/Harmonic](https://sayyedhash888.github.io/Harmonic)

A readable, beginner-friendly DSL that transpiles clean English-style syntax into **Rust, Python, JavaScript, Java, C++, C#, and C**.

---

## Research & Publications

1. **Strategic Architecture and Hardware Optimization of Small Language Models for Local Code Synthesis** *(Oct 2026)*  
   📄 DOI: [`10.5281/zenodo.23409664`](https://doi.org/10.5281/zenodo.23409664)  
   *Covers CPU-only local inference bottlenecks, FIM code completion, quantization trade-offs, and memory-constrained deployment.*

2. **Small Language Model (SLM) Integration and Performance Analysis** *(Jul 2026)*  
   📄 DOI: [`10.5281/zenodo.21396947`](https://doi.org/10.5281/zenodo.21396947)  
   *Covers QLoRA fine-tuning (`Qwen2.5-0.5B` / `H-Ai`), GGUF export, KV-cache behavior, and edge inference.*

---

## Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | Python, TypeScript, JavaScript, SQL, Rust, HTML/CSS |
| **Frontend & Edge** | Next.js, Tailwind CSS, Cloudflare Workers, Durable Objects, Vercel, Netlify |
| **AI & Agent Infra** | Model Context Protocol (MCP), Ollama, QLoRA, GGUF, Scikit-Learn, Pandas, NumPy |
| **Databases & Auth** | SQLite, MySQL, Supabase, IndexedDB, Clerk |
| **Tools & Workflows** | Git, GitHub, Docker/WSL2, PyCharm, JupyterLab, Obsidian |

---

## Philosophy

> Build useful infrastructure, not thin wrappers.  
> Measure tokens, latency, and memory—never guess.  
> Open-source tools that help other builders ship faster.
