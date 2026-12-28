# B03 Phase 0 Report — C#/.NET Host $\leftrightarrow$ C11 Sidecar Wire Contract

**Phase label:** Phase 0: C#/.NET Host $\leftrightarrow$ C11 Sidecar Wire Contract

**Original gate criterion (or auxiliary phase note):** 100,000 consecutive C# $\leftrightarrow$ C11 `PRP1`/`RCP1` round-trips complete with $p_{50} < 10\,\mu\text{s}$ and zero GC allocations on the C# hot path.

**Status:** PARTIAL (pass=false)

**Reason:** PARTIAL: Python reference probe functional checks passed (ok=True) on synthetic fixtures and local evidence is recorded in qualification/b03_core.json, but the full original criterion is not met. Blocking/partial gaps: C# <-> C11 100,000 round-trips p50 < 10 us and zero GC allocations NOT executed (no C#/C11 toolchain); Python pipe reference only; native PNRG1 workflow latency ~1.77 us NOT measured; Python replay only

**Bound cards (v2.0, not individually adjudicated):** 156 (108 PV, 48 FF, 15 anchors)

**Probe:** `b03_core` ok=True

**Probe scope notes:** Helios plastic-track/PDAP/rollback/melt logic on synthetic fixture; signed grammar and trace ledger local evidence only.

## Observed metrics (Python reference, synthetic fixtures)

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

## Target misses / environment blockers

- C# <-> C11 100,000 round-trips p50 < 10 us and zero GC allocations NOT executed (no C#/C11 toolchain); Python pipe reference only
- native PNRG1 workflow latency ~1.77 us NOT measured; Python replay only

## Honesty notes

- PASS applies only where the probe directly exercised the local predicate; native/C11/C#/Linux/TPM/QEMU/browser/TeX/third-party scope is never claimed from Python substitutes.
- Synthetic fixtures are used; no card compliance is claimed from this phase evidence.
- PRODUCTION HOLD remains for the build.
