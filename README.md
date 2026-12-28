# B03 — Helios_CartWheel_Crystallize_Melt_Sidecar

**Title:** Continual-Learning Neuro-Symbolic Sidecar for Helios IDE (v3.1.6+) / CartWheel UI
**Doc ID:** `MPW-UMF-8S-003` · **Spec:** `03_Helios_CartWheel_Crystallize_Melt_Sidecar_Master_Prompt_Workflow.md` · **Spec SHA-256:** `d612a0619785438b8d34dff99fcfab296122e4ddcacc27682e4de4329fe8ba53`
**Execution ID:** `B03-refimpl-python-1.0.0` · **Mode:** Python reference implementation on synthetic fixtures (Windows x64, Python 3.15.2)
**Status:** EXECUTED (Python reference scope, honest gate labeling); **PRODUCTION HOLD remains**.

## What this build is
Helios/CartWheel continual-learning sidecar: plastic-track convention absorption, L5 PDAP ablation, signed workflow promotion/replay, API-change ANOMALY_MELT and v+1 re-crystallization, PRP1/WNT1/RCP1 ledger traceability.

## Phase / gate summary
| Phase | Short title | Gate criterion present | Status | Bound cards |
|---:|---|:---:|---|---:|
| 0 | C#/.NET Host $\leftrightarrow$ C11 Sidecar Wire Contract | yes | **PARTIAL** | 156 |
| 1 | Plastic Track Implementation (`MacfDistill16`, `SwarmDistill16`, `L4`, `L5 PDAP`) | yes | **PASS** | 162 |
| 2 | Regime Routing (`0xab`) & Crystallization Promotion Pipeline | yes | **PARTIAL** | 662 |
| 3 | Bidirectional Melt & Axiom Inversion (Levels 10–11) | yes | **PASS** | 203 |
| 4 | CartWheel UI Observability & `QJournal` Audit Integration | yes | **PARTIAL** | 444 |
| 5 | Multi-Session Longitudinal Stress Test | no (auxiliary) | **OPEN** | 300 |

Gate summary (G00 gate phases only): PASS=2, PARTIAL=3, BLOCKED=0, OPEN=0 of 5.
Auxiliary crosswalk phases without G00 criteria are OPEN and do not alter the gate tally.

## Reproduce / verify
- Run pipeline: `python src/run_b03.py` (cwd = build folder)
- Cold replay: `python src/replay_b03.py --out verification/replay/run1/digest.json`
- Preflight: `python src/preflight_b03.py`
- Tests: `python -m pytest tests/test_b03.py -q`
- Reports: `python src/write_reports_b03.py`

## Key evidence
- Timing-stripped replay digest: `f502f4854338f5209e97d9c705039b5350bbf04cbedd307f2935ae15e15dd6e2` (3 cold replays: PASS)
- Tests: PASS (10 passed, log `logs/pytest.log`)
- Preflight: PASS (17/17 required; informational failures: ['c11_compiler_available', 'tex_toolchain_available', 'verilator_iverilog_available', 'tpm_or_hsm_available', 'linux_target_available', 'cuda_gpu_available'])
- Dossier: `dossier/` (flattened key evidence) · Checksums: `SHA256SUMS.txt`
- Source register: `registry/source-register.md` · Honest accounting: `task-evidence.md` (**0 of 1927 bound cards claimed satisfied**)
- Failure cards: `failure-cards.md` · Limitations: `limitations.md`

## Honesty boundary
Python reference only; native C11/C#/ARM64/Linux/TPM/QEMU/FPGA/browser/TeX/third-party audits are NOT executed unless explicitly shown as local evidence. Timing-stripped digest replays are reproducible; wall-clock figures are single-host indicative. Finished Future archive verdicts are context only and were not used as evidence. PRODUCTION HOLD is not lifted.
