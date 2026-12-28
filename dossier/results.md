# B03 — Results

**Status line:** P0:PARTIAL / P1:PASS / P2:PARTIAL / P3:PASS / P4:PARTIAL / P5:OPEN
**Gate tally (G00 gate phases):** PASS=2, PARTIAL=3, BLOCKED=0, OPEN=0 (total 5; auxiliary phases are OPEN). **PRODUCTION HOLD remains.**

## Phase results
| Phase | Short title | Status | Reason (see validation/phase_N.json for full text) |
|---:|---|---|---|
| 0 | C#/.NET Host $\leftrightarrow$ C11 Sidecar Wire Contract | **PARTIAL** | PARTIAL: Python reference probe functional checks passed (ok=True) on synthetic fixtures and local evidence is recorded in qualification/b03_core.json, but the full original criterion is not met. Blocking/partial gaps: C# <-> C11 100,000 round-trips p50 < 10 us and zero GC allocations NOT executed (no C#/C11 toolchain); Python pipe reference only; native PNRG1 workflow latency ~1.77 us NOT measured; Python replay only |
| 1 | Plastic Track Implementation (`MacfDistill16`, `SwarmDistill16`, `L4`, `L5 PDAP`) | **PASS** | PASS in Python reference scope on synthetic fixtures: all probe functional checks passed (probe ok=True) and local predicates of this gate were directly exercised in qualification/b03_core.json. Native/third-party/real-data scope limits remain documented in limitations.md. |
| 2 | Regime Routing (`0xab`) & Crystallization Promotion Pipeline | **PARTIAL** | PARTIAL: Python reference probe functional checks passed (ok=True) on synthetic fixtures and local evidence is recorded in qualification/b03_core.json, but the full original criterion is not met. Blocking/partial gaps: C# <-> C11 100,000 round-trips p50 < 10 us and zero GC allocations NOT executed (no C#/C11 toolchain); Python pipe reference only; native PNRG1 workflow latency ~1.77 us NOT measured; Python replay only |
| 3 | Bidirectional Melt & Axiom Inversion (Levels 10–11) | **PASS** | PASS in Python reference scope on synthetic fixtures: all probe functional checks passed (probe ok=True) and local predicates of this gate were directly exercised in qualification/b03_core.json. Native/third-party/real-data scope limits remain documented in limitations.md. |
| 4 | CartWheel UI Observability & `QJournal` Audit Integration | **PARTIAL** | PARTIAL: Python reference probe functional checks passed (ok=True) on synthetic fixtures and local evidence is recorded in qualification/b03_core.json, but the full original criterion is not met. Blocking/partial gaps: C# <-> C11 100,000 round-trips p50 < 10 us and zero GC allocations NOT executed (no C#/C11 toolchain); Python pipe reference only; native PNRG1 workflow latency ~1.77 us NOT measured; Python replay only |
| 5 | Multi-Session Longitudinal Stress Test | **OPEN** | Auxiliary phase from v2.0 phase crosswalk (no G00 original gate criterion): multi-session longitudinal stress not executed in this pass; PRODUCTION HOLD remains. |

## Probe summary
- Probe: `b03_core` · ok: `True`
- Notes: Helios plastic-track/PDAP/rollback/melt logic on synthetic fixture; signed grammar and trace ledger local evidence only.
- Target misses / environment blockers (2):
  - C# <-> C11 100,000 round-trips p50 < 10 us and zero GC allocations NOT executed (no C#/C11 toolchain); Python pipe reference only
  - native PNRG1 workflow latency ~1.77 us NOT measured; Python replay only

## Observed metrics (Python reference, full precision)
```json
{
  "absorbed_at_interaction": 2,
  "eligible_masks": 7,
  "ledger_verified": true,
  "melt_on_api_change": true,
  "pdap_masks_satisfied": 7,
  "replay_bit_exact": true,
  "rollback_within_cycle": true,
  "signed_workflows": 5,
  "unrelated_rules_preserved": true
}
```

## Verification results
- **Replay digest:** `f502f4854338f5209e97d9c705039b5350bbf04cbedd307f2935ae15e15dd6e2`
- **Cold replays:** PASS (["f502f4854338f5209e97d9c705039b5350bbf04cbedd307f2935ae15e15dd6e2", "f502f4854338f5209e97d9c705039b5350bbf04cbedd307f2935ae15e15dd6e2", "f502f4854338f5209e97d9c705039b5350bbf04cbedd307f2935ae15e15dd6e2"])
- **Pytest:** PASS — 10 passed, 0 failed (`logs/pytest.log`)
- **Preflight:** PASS — required 17/17; informational failures: ['c11_compiler_available', 'tex_toolchain_available', 'verilator_iverilog_available', 'tpm_or_hsm_available', 'linux_target_available', 'cuda_gpu_available'] (`preflight/report.json`)

## Honest interpretation
The Python reference demonstrates the local mechanics and fail-closed predicates recorded in the probe metrics on synthetic fixtures. PASS statuses are limited to directly exercised local predicates. Native, cross-OS, hardware, real-data, and third-party audit portions remain PARTIAL/BLOCKED/OPEN as listed in `limitations.md` and `failure-cards.md`. No card compliance is claimed.
