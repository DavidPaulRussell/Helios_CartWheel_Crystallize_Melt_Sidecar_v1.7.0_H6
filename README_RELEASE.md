# B03 — Helios CartWheel Crystallize/Melt Sidecar (`v1.7.0` / `H6`)

Copyright (C) 2026 RUSSELL PHILIP SMITHSON
Licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [`LICENSE`](LICENSE), [`COPYRIGHT`](COPYRIGHT), and [`NOTICE`](NOTICE).

> **Immutability Note:** The original locked build documentation remains unmodified in [`README.md`](README.md) to preserve byte-for-byte integrity against [`SHA256SUMS.txt`](SHA256SUMS.txt) (`87/87` entries verified). All gate statuses (`PASS=2`, `PARTIAL=3`, `OPEN=0` of 5 G00 gates) and **PRODUCTION HOLD** remain unchanged.

## Overview

`B03_Helios_CartWheel_Crystallize_Melt_Sidecar` (`MPW-UMF-8S-003`, `B03-refimpl-python-1.0.0`) is the continual-learning neuro-symbolic sidecar reference implementation for Helios IDE (v3.1.6+) and CartWheel UI, paired with the hardened `neural_research_kits` repository integration package.

- **Package Version:** `1.7.0`
- **Release Line:** `v1.7.0-neural-kits-hardened`
- **Hardening Revision:** `H6` (Audit Schema `neural-kit-audit/v7`)
- **Locked Timing-Stripped Replay Digest:** `f502f4854338f5209e97d9c705039b5350bbf04cbedd307f2935ae15e15dd6e2`
- **Sidecar Stable Application Digest (12/12 kits PASS):** `15515dbdb66d356c843fac9e2493be6c894950439bd589cf855e41713d022527`

## What Changed in `v1.7.0` (`H6`)

1. **Zero-`exec()` Affine Specialization (`neural_research_kits/affine.py`):** Replaced dynamic `exec()`/`compile()` generation in `CompiledAffineLaw` with a pre-folded pure-Python closure (`_make_fast_eval()`), added strict integer and exact 2-element input validation, and guarded `benchmark()` against zero-duration division.
2. **AST-Based Security Auditing (`neural_research_kits/audit.py`):** Upgraded Python security scanning from regex matching to AST inspection and added comment-aware JavaScript scanning, eliminating false positives (`0` findings in `neural_research_kits/`).
3. **Strict JSON & Version Consistency (`runner.py`, `bindings.py`, `audit.py`):** Added `_json_loads_strict` (rejecting duplicate keys and `NaN`/`Infinity`) and automated `version_consistency_ok` checks across package metadata and docs.
4. **GPL-3.0 Licensing & Release Docs:** Added verbatim GNU GPL v3.0 `LICENSE`, `COPYRIGHT`, `NOTICE`, and this `README_RELEASE.md`, all hashed in `SHA256SUMS_REPO_INTEGRATION.txt` (17 entries).
5. **CI & Tests:** Expanded `tests/test_neural_kits.py` to 18 tests and updated `.github/workflows/ci.yml` to run across Python 3.10, 3.11, and 3.12.

## Quick Verification

```sh
python -m neural_research_kits version
python -m neural_research_kits verify
python -m neural_research_kits apply --quiet --check-stored
python -m neural_research_kits audit --summary
python -m pytest -q tests/test_neural_kits.py
```

When full UMF8S workspace assets (`_framework`, `work/specs.json`) are mounted, run `python -m pytest -q tests/test_b03.py` as well.

## License, Copyright & Notice

- [`LICENSE`](LICENSE) — Verbatim GNU General Public License, Version 3.0
- [`COPYRIGHT`](COPYRIGHT) — `Copyright (C) 2026 RUSSELL PHILIP SMITHSON` and scope terms
- [`NOTICE`](NOTICE) — Provenance, locked evidence, and third-party sidecar notices
- [`CHANGELOG.md`](CHANGELOG.md) — Full revision history through `v1.7.0` (`H6`)
