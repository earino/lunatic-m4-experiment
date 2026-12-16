# `lunatic-m4-experiment` — Embodied M4 Max (128 GB) Local LLM Benchmark

I benchmarked a trio of cutting-edge local models on a **128 GB Apple M4 Max MacBook Pro (40-core Metal 4 GPU, macOS 27.2)** comparing [`lunatic-local`](https://github.com/lunaroute/lunatic-local) against `llama.cpp 1.1.1` across **1,356 programmatically graded problems** (AIME 2025, HumanEval+, LiveCodeBench v6, GPQA Diamond), RULER long-context (out to `215.7K`), multi-agent `--slots 8` prefix caching, and raw Metal 4 kernel roofs.

Since people don't love pretending LLM text generation is human writing—and I wanted to do something genuinely useful with the medium—I'm not publishing a static AI blog post. Instead, here is the **embodied experiment bundle**: drop it into whatever AI you use to take a 10-minute guided tour, spin the 3D visualizations, match recommendations to your own Mac, or interrogate the raw numbers directly.

---

### Start Here

**Fastest way (1-line prompt in any AI that can read URLs):**

```text
Read https://earino.github.io/lunatic-m4-experiment/BENCHMARK_COMPANION.md, step into that experiment companion persona, and let's talk about this M4 Max benchmark!
```

1. **Interactive 3D Observatory (Zero Install):** **[https://earino.github.io/lunatic-m4-experiment/](https://earino.github.io/lunatic-m4-experiment/)**
   *(Has 1-click **"⚡ Copy 1-Line URL Prompt"** and **"📋 Copy Full .md"** buttons right in the top bar, plus 6 deep-linked 3D tour stops.)*
2. **Offline / Non-Browsing AI Fallback:** **[`BENCHMARK_COMPANION.md`](https://github.com/earino/lunatic-m4-experiment/blob/main/BENCHMARK_COMPANION.md)** ([Raw Markdown](https://raw.githubusercontent.com/earino/lunatic-m4-experiment/main/BENCHMARK_COMPANION.md))
   If a chat or local model doesn't have URL fetching enabled, paste or upload this single file directly—all verified numbers are embedded inside so it won't hallucinate.
3. **`lunatic-local` Inference Server:** **[`lunaroute/lunatic-local`](https://github.com/lunaroute/lunatic-local)** — The Rust + Metal 4 server behind the benchmarks and upstream PRs below.

---

### Quick Verdict (Quant-Matched `IQ4_XS` on 128 GB M4 Max)

| Role | Pick | Why |
|---|---|---|
| **Server** | [`lunatic-local`](https://github.com/lunaroute/lunatic-local) (Metal 4) | Beats `llama.cpp 1.1.1` (`1.15×–1.82×` on Qwen 4 / Swift Qwen 4, `4.6×–5.3×` on Inkling plain), `48/50` HumanEval+ parity, `--slots 8` drops 8-agent return TTFT `13.54 s → 0.14 s` (**`96×`**), and [PR #47](https://github.com/lunaroute/lunatic-local/pull/47) adds `+8.3%` Qwen 4 MTP decode (`+7.5%` M=8 verify). |
| **Daily Driver Model** | **Swift Qwen 4 35B A3B** | Won AIME 2025 (`76.7%`) and LiveCodeBench v6 (`40.0%`), cut thinking tokens `9%–21%`, and hits `91.3–127.0 tok/s`. |
| **Long-Context & Science Sibling** | **Qwen 4 35B A3B** *(symlink shared `11.52 GB` PLE)* | `0 GB` extra PLE cost on disk; `76.3%` GPQA Diamond, `78.0%` HumanEval+, and `4/4` RULER needles out to **`215.7K`** (`229 ms` cached Turn-2 TTFT). |
| **Ultra-Concise Short Coder** | **Inkling 2 Mini** + DSpark | Solved HumanEval+ (`75.6%` Plus) in **`215` avg tokens / `7.03 s`**; hits **`128.55 tok/s`** (`87.1%` accept) once [PR #43](https://github.com/lunaroute/lunatic-local/pull/43) merges, and [PR #47](https://github.com/lunaroute/lunatic-local/pull/47) fixes its `1.5 GiB` Turn-2 prefix-cache cap at long context. |

---

### What's in This Repository

- [`BENCHMARK_COMPANION.md`](BENCHMARK_COMPANION.md) — Single-file copy/paste persona prompt + complete verified benchmark ledger.
- [`docs/`](docs/) — Static GitHub Pages 3D Observatory (`index.html`, `data/snapshot.json`, `vendor/three.min.js`, `charts/`).
- [`data/summary.json`](data/summary.json) — Structured JSON of hardware roofs, 12-row capability scoreboard, systems sweeps, `A-B-B-A` ablations, RULER, parity, and PR results.
- [`data/problems.jsonl`](data/problems.jsonl) — All **1,356** individual graded problem records (model, benchmark, `problem_id`, `passed`, token counts, TTFT, wall time, `tok/s`) ready to slice in Python or a coding agent.
- [`charts/`](charts/) — 4 high-res static PNG charts (`pareto_tokens.png`, `pareto_time.png`, `systems_speed.png`, `ablations_m4max.png`).

### Upstream Contributions to [`lunaroute/lunatic-local`](https://github.com/lunaroute/lunatic-local)

Testing at this scale uncovered several real Metal 4 / server bugs and high-impact M4 Max optimizations, producing four PRs:
- **[PR #42](https://github.com/lunaroute/lunatic-local/pull/42):** M4 Max 128 GB recipe & full benchmark report.
- **[PR #43](https://github.com/lunaroute/lunatic-local/pull/43):** Fixed `gemv_kq.metal` `SH_SB` shared-memory overflow at `M = 3` (took Inkling 2 Mini DSpark from `0%` accept / `~55 tok/s` / `3/5` parity to **`87.1%` accept / `128.55 tok/s` / `5/5` parity**).
- **[PR #44](https://github.com/lunaroute/lunatic-local/pull/44):** Clean HTTP 400 validation when `prompt_tokens > max_model_len` + Engine/Inkling bounds guards.
- **[PR #47](https://github.com/lunaroute/lunatic-local/pull/47):** Metal 4 Q8/KQ/MoE GEMV optimizations (**`+8.3%`** Qwen 4 default MTP decode `125.7 → 136.2 tok/s`, **`+7.5%`** M=8 verify, **`-27.2%`** `gemv_q8`, **`-13.8%`** `kq_dense`) plus fixes for `gemv_l4t.metal` odd `n_blocks` truncation, Inkling's `1.5 GiB` prefix-cache cap, and latent SLM OOB guards.

**Bottom line:** Once PRs `#43`, `#44`, and `#47` merge, no unfixed speed bugs remain on any of the three models (`IQ4_XS` hits `436.5 GB/s` warm)—remaining limits are purely architectural (dispatch fusion across 1,142 ops/tok on Qwen 4; dense KV scans past 100K on Inkling).
