# Marcin Szul — Founder @ AIONS

**[Live Landing & Beta](https://aions.lore-arc.org)** · **[Interactive Cockpit Demo](https://aions.lore-arc.org/demo)** · **[Pure-Rust AI Office & Engram (`v0.2.0`)](https://github.com/Marcin-Szul/aions-terminator-office)**

![AIONS Cockpit Showcase](assets/aions-showcase.png)

Building **100% Pure-Rust / C / TypeScript** AI systems on a bare-metal Proxmox GPU lab (`Dual-Xeon + Tesla P40 24 GiB + 2x Tesla M60 8 GiB`):

- **[`aions-terminator-office`](https://github.com/Marcin-Szul/aions-terminator-office) (`v0.2.0`, MIT):** Zero-Python deterministic tool engine for local LLMs — `typst` PDFs in ~50 ms, native ECMA-376 `.xlsx` formulas, `i128` financial math, **`aions-engram`** (`19–52 µs` zero-VRAM DDR4 fact socket, `122` facts across 6 domains), and **`Bielik-11B-v3.2` Neural Socket + `LFM3-Omni` Full-Duplex Voice**.
- **[AIONS Web & Companion](https://aions.lore-arc.org) (`$0` Free):** Fixed-seat browser cockpit uniting `Claude Code`, `Codex`, `Antigravity`, local `llama.cpp` models, 2-way Telegram voice dispatch, and human teammates in one tab.
- **Upstream `#![no_std]` Rust Kernel Contributions ([`nvdriver/nvdriver`](https://github.com/nvdriver/nvdriver)):**
  - [`nvdriver/nvdriver#969`](https://github.com/nvdriver/nvdriver/pull/969) — `rmapi: fix Tesla M60 short name and Tesla P40 PCIe CE caps parity`
  - [`nvdriver/nvdriver#970`](https://github.com/nvdriver/nvdriver/pull/970) — `mmu/vram: never admit unprobed Tesla M60/P40 on 16 GiB fallback`
