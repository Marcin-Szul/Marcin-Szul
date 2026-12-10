# Marcin Szul — Founder @ AIONS

**[Live Landing & Beta](https://aions.lore-arc.org)** · **[Interactive Cockpit Demo](https://aions.lore-arc.org/demo)** · **[Pure-Rust AI Office & Reliability Suite (`v0.3.0`)](https://github.com/Marcin-Szul/aions-terminator-office)**

![AIONS Cockpit Showcase](assets/aions-showcase.png)

Building **100% Pure-Rust / C / TypeScript** AI systems on a bare-metal Proxmox GPU lab (`Dual-Xeon + Tesla P40 24 GiB + 2x Tesla M60 8 GiB`):

- **[`aions-terminator-office`](https://github.com/Marcin-Szul/aions-terminator-office) (`v0.3.0`, MIT / Apache-2.0):** Zero-Python deterministic tool & reliability suite — `typst` PDFs in ~50 ms, native `.xlsx` formulas, `i128` financial math, **`aions-engram`** (`19–52 µs` zero-VRAM DDR4 fact socket, `122` facts), **`oi-kit-embedded`** (`45/45` tests), **`agent-reliability-core`**, and **`Bielik-11B-v3.2` Neural Socket + `LFM3-Omni` Full-Duplex Voice**.
- **[AIONS Web & Companion](https://aions.lore-arc.org) (`$0` Free):** Fixed-seat browser cockpit uniting `Claude Code`, `Codex`, `Antigravity`, local `llama.cpp` models, 2-way Telegram voice dispatch, and human teammates in one tab.
- **Upstream `#![no_std]` Rust Kernel Contributions ([`nvdriver/nvdriver`](https://github.com/nvdriver/nvdriver)):**
  - [`nvdriver/nvdriver#969`](https://github.com/nvdriver/nvdriver/pull/969) — **MERGED** (`rmapi: fix Tesla M60 short name and Tesla P40 PCIe CE caps parity`, verified on physical `Tesla P40` CUDA silicon)
  - [`nvdriver/nvdriver#970`](https://github.com/nvdriver/nvdriver/pull/970) — **MERGED** (`mmu/vram: never admit unprobed Tesla M60/P40 on 16 GiB fallback`)
  - [`nvdriver/nvdriver#986`](https://github.com/nvdriver/nvdriver/pull/986) — **MERGED** (`mmu/vram: add observed 0x4000_0309 Tesla P40 0x100ce0 golden vector`)
- **Upstream Rust agent / MCP fixes (in review):**
  - [`modelcontextprotocol/rust-sdk#1608`](https://github.com/modelcontextprotocol/rust-sdk/pull/1608) — **OPEN** (`fix(transport): propagate sse_retry to LocalSessionManager`)
  - [`aaif-goose/goose#14116`](https://github.com/aaif-goose/goose/pull/14116) — **OPEN** (`fix(providers): retry non-streaming HTTP errors in github_copilot`)
