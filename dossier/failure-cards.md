# B03 — Failure Cards

Each environment gap or unmet quantitative target from the probe is recorded below. PRODUCTION HOLD remains until native/real-data/audit gaps are closed.

## FC-B03-01 — Unmet / blocked target

- **Status:** OPEN (honest gap, not worked around with a substitute claim)
- **Description:** C# <-> C11 100,000 round-trips p50 < 10 us and zero GC allocations NOT executed (no C#/C11 toolchain); Python pipe reference only
- **Evidence:** `qualification/b03_core.json`, `limitations.md`, `validation/phase_*.json`
- **Next action:** See `next-iteration-plan.md`; acquire the required native toolchain/hardware/real dataset/auditor and rerun with direct evidence.

## FC-B03-02 — Unmet / blocked target

- **Status:** OPEN (honest gap, not worked around with a substitute claim)
- **Description:** native PNRG1 workflow latency ~1.77 us NOT measured; Python replay only
- **Evidence:** `qualification/b03_core.json`, `limitations.md`, `validation/phase_*.json`
- **Next action:** See `next-iteration-plan.md`; acquire the required native toolchain/hardware/real dataset/auditor and rerun with direct evidence.

## FC-B03-99 — Production hold

- **Status:** OPEN
- **Description:** PRODUCTION HOLD remains; not all G00/SQG gates are green and no external audit/certification was performed.
- **Evidence:** results.md, preflight/report.json, validation/phase_*.json
- **Next action:** Complete next-iteration-plan and obtain explicit operator approve under RFC-UMF-SI-001.
