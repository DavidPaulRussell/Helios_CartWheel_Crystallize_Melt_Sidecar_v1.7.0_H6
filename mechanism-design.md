# B03 — Mechanism Design (Reference Implementation)

## Execution model
- Single-process Python reference pipeline (`b03_core`) on deterministic synthetic fixtures.
- Shared primitives in `execution/_framework/core.py`: canonical JSON, SHA-256 hash-chain ledger, pure-Python RFC 8032 Ed25519 (RFC vector self-test in B13), Q31 fixed-point/`AffineLaw`, exact `Fraction` linear algebra (`det/solve/matvec/matmul`), TIFF writer/reader, software binary128 arithmetic.
- Probe qualification output: `qualification/b03_core.json` (full metrics incl. timing); phase evidence: `validation/phase_*.json`; timing-stripped digest: `validation/replay_baseline.json`.

## Checks exercised
Helios plastic-track/PDAP/rollback/melt logic on synthetic fixture; signed grammar and trace ledger local evidence only.

Observed metrics:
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

## Determinism & replay
- Replay digest is SHA-256 over canonical JSON of: build id, spec SHA-256, static implementation bundle hashes, timing-stripped probe result, and phase statuses.
- Timing/unstable keys are recursively stripped (rule recorded in `config.json` → `determinism`).
- Three cold subprocess replays recompute the digest independently and must match the baseline; status stored in `validation/replay.json`.

## Boundary / contract
- `contract/boundary.schema.json`: wire contract with 16B header (mega) and PRP1 80 B / WNT1 96 B / RCP1 96 B sizes, exact Q31/Fraction numerics and Ed25519 warrant fields.
- `contract/errors.json`: disjoint `E_AUTH | E_TYPE | E_BOUND | E_CLOSURE` error space with fail-closed semantics.
- Wire contract is represented in Python models/schemas, not compiled C11/C# structs.
