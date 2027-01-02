# SPECTRA: Symbolic Program Execution and Corner-Targeted Robust Analog Optimization

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PDK: SkyWater SKY130](https://img.shields.io/badge/PDK-SkyWater%20SKY130-0072B2.svg)](pdk/sky130/)
[![Simulator: ngspice 42](https://img.shields.io/badge/Simulator-ngspice%2042-009E73.svg)](https://ngspice.sourceforge.io/)

**Anonymous Reproducibility Artifact** (<https://github.com/spectra-anon-2027/SPECTRA>) · Extended Technical Report: [`SPECTRA_Technical_Report.pdf`](SPECTRA_Technical_Report.pdf) ([`docs/SPECTRA_Technical_Report.pdf`](docs/SPECTRA_Technical_Report.pdf)) · Integrity Manifest: [`SHA256SUMS.txt`](SHA256SUMS.txt)

**SPECTRA** is a training-free bilevel analog synthesis and transistor-sizing framework that compiles natural-language circuit specifications into **45-corner PVT-verified** and **Pelgrom-mismatch-checked** SKY130 130 nm BSIM4 netlists under strict SPICE simulation and language-model call budgets.

Alongside the framework, this repository releases **SPECTRA-Bench** and **SPECTRA-Bench-H**: a post-freeze SPICE-certified multi-corner benchmark suite (`59` held-out tasks across `12` circuit families), third-party **AnalogGym** transfer tasks (`31` certified tasks across `16` three-stage topologies), Croissant 1.0 metadata (`data/bench/croissant.json`), and a locked condition-unit evaluation harness covering ten fixed-topology sizers and five open-topology synthesis rows.

---

## 1-Command Pure-CPU Quickstart (`< 15s`, Zero API Keys, Zero Network)

Run the standalone Croissant 1.0 digest audit, contract & AST-sandbox self-checks, exact DP Wilcoxon tie-handling test, raw-trajectory reconciliation, and zero-leak self-audit:

```bash
python verify_artifact.py
```

`verify_artifact.py` executes four verification stages on pure CPU:
1. **Croissant 1.0 & Frozen Suite SHA-256 Audit**: Verifies `SHA256SUMS.txt`, syntax-compiles all staged `.py` files via `py_compile`, verifies `SPECTRA_Technical_Report.pdf`, and recomputes SHA-256 digests of all 10 released `data/bench/*.jsonl` suites against `data/bench/croissant.json` and `data/bench/heldout_manifest.json` (`59` held-out = `35` robust + `24` nominal across `12` families; `31` AnalogGym = `15` robust + `16` nominal across `16` topologies).
2. **Contract, AST Sandbox & Statistical Self-Checks**: Executes `scripts.smoke_contracts.main()`, `scripts.test_sandbox_check` (confirming AST sandbox checking blocks unsafe constructs while permitting circuit identifiers such as `"input"` in strings/comments), and `scripts/aggregate_c27.py --self-check` (exact dynamic-programming Wilcoxon signed-rank mid-rank tie + Holm step-down regression check).
3. **Paper Table & Raw Trajectory Reconciliation**: Recomputes and asserts all headline numbers across primary native-protocol sizing, shared-exchange sizing, open-topology end-to-end synthesis, capability scaling, `AnalogGym` transfer (`48.39%`), $2\times 2$ mechanistic factorial (`+15.71 pp` promotion, `+10.95 pp` early exit), cross-optimizer protocol transfer (`GLOVA-style` `20.00% -> 52.86%`), and `166`-fault root-cause localization (`91.57%` Top-3) directly from `results/` summaries and `8,013` packaged raw cell records.
4. **Metadata & Path Hygiene Check**: Verifies absence of unredacted commit identifiers, local user paths, or compiler banners across packaged files and technical report PDFs.

---

## Core Architecture (`spectra/`)

- **Stage 1 — Symbolic $g_m/I_D$ Intent Compilation (`spectra/agent/dsl.py`, `spectra/sim/lut.py`, `spectra/sim/netlist.py`)**: Synthesizes a sandboxed Python program over compact physical variables ($g_m/I_D$, channel lengths $L$, branch currents $I_D$, compensation ratios) that enforces differential matching, current-mirror ratios, and pole-zero tracking by construction while emitting analytical metric self-predictions. Pre-characterized 30-table SKY130 BSIM4 lookup tables deterministically invert $(g_m/I_D, L, I_D, V_{DS}, V_{SB})$ into physical device widths, and static ERC rejects floating nets, illegal bulk ties, and geometry violations at zero simulation cost.
- **Stage 2 — Four-Channel Diagnosis & Bilevel Repair (`spectra/agent/diagnose.py`, `spectra/agent/fixed_topology.py`, `spectra/opt/`)**: Evaluates active-set candidates via batched `ngspice-42` DC, AC, transient, and noise testbenches while charging one condition unit per `(candidate, PVT corner)` pair. Converts failed incumbents at zero LLM cost into `(C1)` Shortfall, `(C2)` $V_{\text{dsat}}$ / OP headroom, `(C3)` Mismatch, and `(C4)` Sensitivity channels (**91.57% Top-3** / **77.11% Top-1** root-cause fault localization across 166 injected SKY130 faults vs. **60.84% Top-3** for rule heuristics), steering hierarchical repair between parameter-box updates (`REFINE` via TPE + trust-region CMA-ES) and accept-if-better symbolic program rewrites (`EDIT`), followed by bounded local raw-box polish.
- **Stage 3 — Lazy Corner Exchange & 45-PVT Sign-Off (`spectra/opt/pvt.py`, `spectra/sim/evaluate.py`)**: Optimizes candidates on a compact active corner set ($|A|\le 6$), screens active-passing candidates across unseen corners via an online ridge corner-shift forecaster in batches of $b=4$ with early exit at the first violation (**3.53** simulations mean rejection cost vs. 44 for full sweeps), promotes violated corners on demand (Propositions 1–2 in [`SPECTRA_Technical_Report.pdf`](SPECTRA_Technical_Report.pdf)), and certifies final netlists out of loop ($V_{45}(N)=0$) across all 45 corners (`{TT, FF, SS, SF, FS}` $\times$ `{-40, 27, 125 °C}` $\times$ `{1.62, 1.80, 1.98 V}`) and 100 Pelgrom mismatch samples.

---

## Summary of Held-Out Benchmark Results

| Study Track | Benchmark Scope & Budget | Key Verified Findings (`results/h27_*_summary.json`) |
|---|---|---|
| **Native-Protocol Sizing** | 59 certified held-out SKY130 tasks across 12 families (35 45-PVT robust + 24 nominal), $B_{\text{sim}}=300$, $B_{\text{LLM}}=12$ | **Highest held-out closure across all quality metrics**: **63.56%** `[50.91, 77.91]` overall closure, **92.37%** TT pass, **51.43%** 45-corner PVT sign-off, **0.2326** worst-corner violation (vs. `0.3948` for Artisan-style and `0.4575` for ADO-LLM-style); statistically outperforms every baseline except ADO-LLM-style under Holm-adjusted Wilcoxon testing ($p_{\text{Holm}} \le 0.0198$, **87.04%** closed directly in $g_m/I_D$ intent space) |
| **Corner Protocols & $2\times 2$ Factorial** | 35 robust held-out tasks across three independent runs | Lazy Corner Exchange (**51.43%**) beats Full 45-Corner Grid (**12.38%**, $p_{\text{Holm}}<0.0001$), TT-Gated Sweep (**23.81%**, $p_{\text{Holm}}=0.0004$), Static 3-Corner (**25.71%**, $p_{\text{Holm}}=0.0009$), and Supply-Extreme 5-Corner (**40.95%**, $p_{\text{Holm}}=0.0313$); $2\times 2$ factorial confirms additive main effects from active-set promotion (**+15.71 pp**, $p=0.0024$) and early exit (**+10.95 pp**, $p=0.0030$) |
| **Cross-Optimizer Protocol Transfer** | 9 inner-loop searchers on 35 robust tasks across two independent runs | Transplanting Lazy Corner Exchange boosts external optimizers by up to **+32.86 PVT pp** (`GLOVA-style` `20.00% -> 52.86%`, $p_{\text{Holm}}=0.0001$; `TPE` `+12.86 pp`; `AutoSizer-style` `+10.00 pp`; `CMA-ES` `+8.57 pp`), lifting mean external PVT closure from **27.50%** to **36.43%** |
| **Capability Scaling** | Claude Haiku 5.5, Claude Sonnet 5.5, Claude Opus 5.5 on 59 held-out tasks | Monotonic fixed-topology scaling (**52.54% $\to$ 59.32% $\to$ 64.41%**, violation down to **0.1978**); **+40.68 pp** gain in open-topology end-to-end synthesis (**32.20% $\to$ 72.88%** closure, **71.43%** 45-PVT, violation **0.4777** vs. **0.9495** for direct netlist generation) |
| **Third-Party Transfer & Fault Localization** | 31 certified `AnalogGym` tasks (16 three-stage topologies); 166 fault cases | **48.39%** verified closure (**82.80%** TT pass, beating ATLAS-style, CMA-ES, and TPE at $p_{\text{Holm}} \le 0.0363$); **91.57% Top-3** (**77.11% Top-1**) transistor fault localization vs. **60.84% Top-3** for rule heuristics |

---

## Repository Structure

```text
├── SPECTRA_Technical_Report.pdf  # Anonymous technical report: proofs, Algorithm 1, datasheet & full tables
├── verify_artifact.py            # Standalone <15s pure-CPU Croissant, contract, sandbox & table verifier
├── SHA256SUMS.txt                # Complete repository SHA-256 manifest
├── spectra/                      # Core framework: gm/Id DSL, AST sandbox, 4-channel diagnosis, Lazy Corner Exchange
│   └── baselines/                # Clean-room fixed-topology and end-to-end baseline adapters
├── data/
│   ├── bench/                    # SPECTRA-Bench-H (59 tasks), SPECTRA-Bench v1 (117), AnalogGym (31), Croissant 1.0
│   └── external/analoggym/       # Upstream BSD-3-Clause AnalogGym subcircuits & testbench definitions
├── pdk/sky130/                   # Apache-2.0 SkyWater SKY130 1.8 V BSIM4 transistor, resistor, PNP & Pelgrom models
├── results/                      # Aggregated statistical summaries & 8,013 commit-scrubbed raw H27/AG trajectories
├── scripts/                      # 37 benchmark runners, post-freeze generators, and statistical aggregators
└── docs/
    ├── SPECTRA_Technical_Report.pdf
    ├── EVALUATION_PROTOCOL.md    # Pre-registered evaluation & statistical protocol
    └── SPECTRA_BENCH_DATASHEET.md# Gebru et al. dataset datasheet
```

---

## Reproducing Benchmarks & Regenerating Tables

```bash
# 1. Install dependencies & run offline CPU verifier + contract/statistical self-checks
pip install -r requirements.txt
python verify_artifact.py
PYTHONPATH=. python -m scripts.smoke_contracts
PYTHONPATH=. python scripts/aggregate_c27.py --self-check

# 2. Pre-characterize 30 SKY130 1.8 V nFET/pFET BSIM4 gm/Id lookup tables (requires ngspice >= 42 on PATH)
PYTHONPATH=. python -m scripts.gen_lut

# 3. Run fixed-topology sizing on SPECTRA-Bench-H
PYTHONPATH=. python -m scripts.run_bench --exp H27_FIX --tasks data/bench/heldout_sizing_tasks.jsonl \
  --strict-sizing --methods spectra,analogcoder,ado_llm,anaflow,artisan,autosizer,atlas,glova,classical_tpe,classical_cmaes

# 4. Re-aggregate held-out summaries, protocol study, and 2x2 factorial from results/raw/
PYTHONPATH=. python scripts/aggregate_h27.py
PYTHONPATH=. python scripts/h27_analyses.py
PYTHONPATH=. python scripts/protocol_study.py
PYTHONPATH=. python scripts/factorial_f.py
```

## License

Code and native `SPECTRA-Bench` specifications are released under the MIT License (`LICENSE`). Redistributed SkyWater SKY130 device models (`pdk/sky130/`) carry the Apache-2.0 License, and adapted `AnalogGym` / `AnalogGym-Opt` files (`data/external/analoggym/`) retain their upstream BSD-3-Clause and MIT licenses.
