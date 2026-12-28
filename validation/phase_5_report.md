# B03 Phase 5 Report — Multi-Session Longitudinal Stress Test

**Phase label:** Phase 5: Multi-Session Longitudinal Stress Test

**Original gate criterion (or auxiliary phase note):** Auxiliary phase from v2.0 phase crosswalk (no G00 original gate criterion): multi-session longitudinal stress not executed in this pass; PRODUCTION HOLD remains.

**Status:** OPEN (pass=false)

**Reason:** Auxiliary phase from v2.0 phase crosswalk (no G00 original gate criterion): multi-session longitudinal stress not executed in this pass; PRODUCTION HOLD remains.

**Bound cards (v2.0, not individually adjudicated):** 300 (276 PV, 24 FF, 16 anchors)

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
