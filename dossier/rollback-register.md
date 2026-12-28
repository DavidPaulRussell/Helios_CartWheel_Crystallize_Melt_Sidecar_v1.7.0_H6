# B03 — Rollback Register

| ID | Mechanism | Evidence | Result |
|---|---|---|---|
| RB-B03-01 | Evidence regeneration rollback: deleting generated evidence and rerunning `src/run_*.py` reproduces baseline digest (timing-stripped) | `validation/replay_baseline.json`, `validation/replay.json` | 3 cold replays identical |
| RB-B03-02 | Probe-level rollback/restore checks (where applicable in probe): Helios plastic-track/PDAP/rollback/melt logic on synthetic fixture; signed grammar and trace ledger local evidence only. | `qualification/b03_core.json` | Recorded in metrics |
| RB-B03-03 | Production rollback | Not applicable: no production deployment; PRODUCTION HOLD remains | OPEN |

No source vault, deliverable package, or external system is modified by this execution; all writes are confined to `execution/B03_Helios_CartWheel_Crystallize_Melt_Sidecar/`.
