# Marcin Szul — Agentic R&D Operator @ AIONS

**[Live Landing & Beta](https://aions.lore-arc.org)** · **[AIONS Film — Welcome to the Future (4.5 min, YouTube)](https://youtu.be/-Sn9ft-X64U)** · **[3-Min Live Engineering Session (YouTube)](https://youtu.be/OVHGnFwuwBE)** · **[Interactive Cockpit Demo](https://aions.lore-arc.org/demo)** · **[Temple x Redox OS (`v0.2.0`)](https://github.com/Marcin-Szul/temple-redox-os)** · **[Spitfire (`v0.4.0`) & Agent Reliability Core (`v0.2.0`)](https://github.com/Marcin-Szul/aions-terminator-office)**

![AIONS Cockpit Showcase](assets/aions-showcase.png)

Building **100% Pure-Rust / C / TypeScript** AI systems on a bare-metal Proxmox GPU lab (`Dual-Xeon + Tesla P40 24 GiB + 2x Tesla M60 8 GiB`):

- **[Live Engineering Video — 25 HTTP Wiretap Replays & Multi-Vendor Resilience (YouTube 1080p)](https://youtu.be/OVHGnFwuwBE):** Unedited `AIONS WEB` session showing fleet continuity when one cloud provider hits quota while `Claude`, local `MiMi 35B` (`Tesla P40`), and `Bielik 11B v3.2` (`8 GB Tesla M60`) run 25 controlled `llama.cpp` replays (`0/5 -> 3/5`) that led to **`crates/aions-revolver`** ([GIF & code](https://github.com/Marcin-Szul/aions-terminator-office)).
- **[`temple-redox-os`](https://github.com/Marcin-Szul/temple-redox-os) (`v0.2.0`, MIT):** Pure-Rust tribute honoring Terry A. Davis's DolDoc workflow on top of an unmodified **Redox OS `0.9.0`** Ring-0 microkernel — `26 KB` `#![no_std]` UEFI Boot Deck chainloader, `25 KB` static `ET_EXEC` Ring-3 `:pipi` VFS scheme with zero-heap streaming `HMAC-SHA256-128`, `~11s` 2-stage KVM boot, and `154/154` tests verified on GitHub Actions Ubuntu CI (`0` external crates in core wire/scheme/UEFI crates; [`TRIBUTE.MD`](https://github.com/Marcin-Szul/temple-redox-os/blob/main/TRIBUTE.MD)).
- **[`aions-terminator-office`](https://github.com/Marcin-Szul/aions-terminator-office) (`v0.4.0`, MIT / Apache-2.0):** Open-core **Spitfire** deterministic contract verification & **`agent-reliability-core` `v0.2.0`** — FSM/data-contract validation, 14 starter matrices, **`RUST_ANVIL`** `bwrap --unshare-net` sandbox synthesis, local multi-tenant quotas, attributable Human–AI provenance, and `90/90` deterministic tests verified on GitHub Actions Ubuntu CI.
- **[AIONS Web & Companion](https://aions.lore-arc.org) (`$0` Free):** Fixed-seat browser cockpit uniting `Claude Code`, `Codex`, `Antigravity`, local `llama.cpp` models, 2-way Telegram voice dispatch, and human teammates in one tab.
- **Upstream `#![no_std]` Rust Kernel Contributions ([`nvdriver/nvdriver`](https://github.com/nvdriver/nvdriver)):**
  - [`nvdriver/nvdriver#969`](https://github.com/nvdriver/nvdriver/pull/969) — **MERGED** (`rmapi: fix Tesla M60 short name and Tesla P40 PCIe CE caps parity`, verified on physical `Tesla P40` CUDA silicon)
  - [`nvdriver/nvdriver#970`](https://github.com/nvdriver/nvdriver/pull/970) — **MERGED** (`mmu/vram: never admit unprobed Tesla M60/P40 on 16 GiB fallback`)
  - [`nvdriver/nvdriver#986`](https://github.com/nvdriver/nvdriver/pull/986) — **MERGED** (`mmu/vram: add observed 0x4000_0309 Tesla P40 0x100ce0 golden vector`)
- **Upstream Rust agent / MCP fixes (in review):**
  - [`modelcontextprotocol/rust-sdk#1608`](https://github.com/modelcontextprotocol/rust-sdk/pull/1608) — **OPEN** (`fix(transport): propagate sse_retry to LocalSessionManager`)
  - [`aaif-goose/goose#14116`](https://github.com/aaif-goose/goose/pull/14116) — **OPEN** (`fix(providers): retry non-streaming HTTP errors in github_copilot`)

### Latest Work (2026-12-17) — ACAE in Rust: deterministic code context for every agent in the office

- **`acae`** — deterministic code/knowledge packer and retriever, rewritten in Rust from a measured earlier pipeline. One command packs a repository into a token-budgeted, secret-redacted context; another answers "where is X in the code?" with ranked symbols and the exact function bodies.
- **Deterministic:** the same repository (334 files, ~109k tokens) packs to the byte-identical result twice, sealed with a BLAKE2b-256 pack hash.
- **Fast enough to sit in front of every question:** `ask` answers in **31–310 ms** on single-project roots and ~4 s across the whole monorepo, on CPU only.
- **Ranking:** BM25 over symbol names, signatures, paths, optional human descriptions, and (new today) string literals inside function bodies — so a search for a log message or an error string finds the function that emits it.
- **Secrets never leave:** keys, tokens and passwords are redacted before anything is packed or returned. Independent review found three leak cases (typed constants, escaped quotes, over-redaction of a neighbouring field); all three are fixed and locked in by regression tests.
- **42/42 tests**, `clippy -D warnings` clean, 7 dependencies. Built from one written spec, then passed through three rounds of independent code review before landing.
- **Live in the office:** exposed as one extra tool on the shared memory bridge, so every agent seat can ask the codebase the same question and get the same answer. Source is not published.

### Milestone (2026-12-16) — Noworodek (NWRD v2): our own GPU inference engine, on par with or ahead of llama.cpp on a 2015 Tesla M60

- **Noworodek (NWRD v2)** — LLM inference engine written from scratch in Rust + CUDA (runtime NVRTC), **zero external Rust crates** (`[dependencies]` is empty). White-box weights: every tensor lives outside the binary in our `.nwrd` format and can be inspected or edited.
- Same model (`Qwen3-4B-Instruct-2507`, 4-bit K-quant), same single GM204 die of a **Tesla M60 (Maxwell, 2015, 8 GB)**, same `wikitext-2` text:

| | Noworodek NWRD v2 | llama.cpp Q4_0 | llama.cpp Q4_K_M | F16 reference |
|---|---|---|---|---|
| Generation | **39.3 tok/s** | 38.2 tok/s | 30.9 tok/s | — |
| Prompt reading (~512 tok) | 327 tok/s | 332 tok/s | 340 tok/s | — |
| Perplexity (ctx 512, 10 chunks, lower = better) | **12.37** | 12.52 | 12.42 | 12.16 |
| File size | 2.50 GB | 2.38 GB | 2.50 GB | 8.05 GB |

<sub>llama.cpp: `llama-bench tg128 / pp512`, `llama-perplexity -c 512 --chunks 10`, all layers on GPU. Noworodek: live generation after a ~40-token prompt; prompt reading on a 507-token prompt; same perplexity setup (2,560 scored tokens).</sub>

- **Hot-swappable skill cartridges** (LoRA + steering vectors + logit bias, built from scratch in the same engine): ~11 ms to mount, <1% speed cost, base weights never modified.
- In production as the Polish full-duplex voice brain of the AIONS office. Engine source is not published.

### Previous Milestone (2026-12-14)

- **AIONS Four Engines** (`aions-revolver`, `aions-spitfire`, `aions-firestarter`, `aions-smack`) in pure Rust.
- **90/90 (100%) Aider Polyglot Rust** (`pig_latin` 22/22, `bowling` 31/31, `poker` 37/37) on a single 24 GB Tesla P40 (`Qwen3.6-35B-A3B`, `enable_thinking: false`, MTP-2) via `aions-spitfire`.
- **SMACKMY BITH UP (`aions-smack v0.1.0`)**: deterministic leak-gate, 6-channel campaign compiler, and video distillation planner.
