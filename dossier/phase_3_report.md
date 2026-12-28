# B03 Phase 3 Report — Bidirectional Melt & Axiom Inversion (Levels 10–11)

**Phase label:** Phase 3: Bidirectional Melt & Axiom Inversion (Levels 10–11)

**Original gate criterion (or auxiliary phase note):** Simulated repo API breaking change triggers `ANOMALY_MELT`, absorbs the new API in the plastic track, and re-crystallizes version $v+1$ with zero loss of unrelated crystallized rules.

**Status:** PASS (pass=true)

**Reason:** PASS in Python reference scope on synthetic fixtures: all probe functional checks passed (probe ok=True) and local predicates of this gate were directly exercised in qualification/b03_core.json. Native/third-party/real-data scope limits remain documented in limitations.md.

**Bound cards (v2.0, not individually adjudicated):** 203 (191 PV, 12 FF, 5 anchors)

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
