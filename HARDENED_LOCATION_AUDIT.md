# Hardened Location Audit - B03_Helios_CartWheel_Crystallize_Melt_Sidecar

- Package version: **1.7.0** / release line **`v1.7.0-neural-kits-hardened`** / hardening revision **H6**
- Audit schema: **`neural-kit-audit/v7`**
- Audit result: **PASS**
- Blocking issues: **0**; warnings: **24**
- Files audited: **177** (1,582,068 bytes; 177 file records; **76,069** text lines)
- Manifest file accounting: **177/177** files covered by checksum manifests or declared manifest-root/generated artifacts; unaccounted **0**
- Per-file SHA-256 digests recorded: **177** (hash algorithm: `sha256`)
- Encoding detail: UTF-16 text logs line-audited: 0; binary/other skipped: 0
- Line metrics: trailing-whitespace lines 0, non-ASCII lines 298, zero-width-character lines 0, max line length 674
- Text parse totals: JSON 58, JSONL 2 (51 records), Python 13 (13 byte-compiled), JavaScript 26/26, YAML 1/1 (unique-key loader), Markdown 64, CSV 0, SHA manifests 4
- Security scan (AST Python + comment-aware JS + secrets): **1** finding(s)

## Integrity checks

| Check | Result |
|---|---|
| Vendor manifest (59 files / 12 kits) | PASS |
| Sidecar evidence and manifests | PASS |
| Original build SHA256SUMS.txt | PASS |
| Cross-document version consistency | PASS |
| Full file accounting (all files covered) | PASS |
| File-level/per-line audit + per-file SHA-256 | PASS |

### SHA-256 manifests verified

| Manifest | Entries | Files checked | Ephemeral skipped | Result | Problems |
|---|---:|---:|---:|---|---|
| `SHA256SUMS.txt` | 87 | 87 | 0 | PASS |  |
| `SHA256SUMS_NEURAL_UPGRADE.txt` | 70 | 70 | 0 | PASS |  |
| `SHA256SUMS_REPO_INTEGRATION.txt` | 17 | 17 | 0 | PASS |  |
| `upgrades/neural_research_kits/SHA256SUMS_UPGRADE.txt` | 68 | 68 | 0 | PASS |  |

## Line-by-line totals by kind

| Kind | Files | Bytes | Lines | Trail ws lines | Non-ASCII lines | Zero-width lines | Max line | Files with issues | Files with warnings |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `gitignore` | 1 | 207 | 14 | 0 | 0 | 0 | 63 | 0 | 0 |
| `js` | 26 | 142,605 | 3,223 | 0 | 15 | 0 | 240 | 0 | 0 |
| `json` | 58 | 964,105 | 65,416 | 0 | 78 | 0 | 443 | 0 | 0 |
| `jsonl` | 2 | 18,984 | 51 | 0 | 0 | 0 | 550 | 0 | 0 |
| `log` | 5 | 4,630 | 33 | 0 | 0 | 0 | 310 | 0 | 2 |
| `md` | 64 | 243,669 | 2,990 | 0 | 205 | 0 | 674 | 0 | 0 |
| `py` | 13 | 142,381 | 3,302 | 0 | 0 | 0 | 318 | 0 | 1 |
| `txt` | 7 | 63,065 | 970 | 0 | 0 | 0 | 143 | 0 | 0 |
| `yml` | 1 | 2,422 | 70 | 0 | 0 | 0 | 164 | 0 | 0 |

## Line-by-line file audit

Every file present at audit time is listed with its size, line count, line-ending style, encoding,
line metrics (tabs, trailing whitespace, max line length), per-line NUL/control-character checks,
parser/syntax result, flags, full SHA-256 digest and manifest accounting coverage.

| File | Kind | Bytes | Lines | Endings | Enc | Tabs | Trail ws | Max len | Status | Covered by | SHA-256 | Flags |
|---|---|---:|---:|---|---|---:|---:|---:|---|---|---|---|
| `.github/workflows/ci.yml` | yml | 2,422 | 70 | lf | utf-8 | 0 | 0 | 164 | ok | integration | 0c44057b347abafb623e4492972108cc746a503ef62c4994cd86d0457a38c95c |  |
| `.gitignore` | gitignore | 207 | 14 | lf | utf-8 | 0 | 0 | 63 | ok | integration | 03b4c04ccd4ac1a40a06b1046c677fe391df1b4d2207539d9475b474b9837b0c |  |
| `CHANGELOG.md` | md | 8,879 | 181 | lf | utf-8 | 0 | 0 | 125 | ok | integration | 3f012d7097c1f71eeb50807af19656a69fa3e278b489c23ba3c9f2b54333ed74 |  |
| `COPYRIGHT` | txt | 1,396 | 28 | lf | utf-8 | 0 | 0 | 77 | ok | integration | 1069f2d179d92b2ce04482b167bd71a562ba13465f9692a61b6f404711b4b380 |  |
| `LICENSE` | txt | 35,149 | 674 | lf | utf-8 | 0 | 0 | 78 | ok | integration | 3972dc9744f6499f0f9b2dbf76696f2ae7ad8af9b23dde66d6af86c9dfb36986 |  |
| `NEURAL_UPGRADE.md` | md | 3,034 | 44 | lf | utf-8 | 0 | 0 | 128 | ok | sidecar-root | a930cad401b01a849c2a08b45f529a9b48821c53fdec8c00a4361b88a07432d8 |  |
| `NOTICE` | txt | 1,243 | 26 | lf | utf-8 | 0 | 0 | 84 | ok | integration | b3e7eb2b2834c79cd2719f8ce18bcf7751c1287171e76ed339b68249c6038fec |  |
| `README.md` | md | 3,063 | 40 | lf | utf-8 | 0 | 0 | 361 | ok | original | 598572bc64879793f8c466ba133a22567a334efb10a39439fe4b54ff7b966d18 |  |
| `README_RELEASE.md` | md | 3,253 | 43 | lf | utf-8 | 0 | 0 | 328 | ok | integration | bbd312162de06a4dcac54c85708870053b8f3af436e85203b674b4258d5240ae |  |
| `SHA256SUMS.txt` | txt | 7,662 | 87 | lf | utf-8 | 0 | 0 | 102 | ok | manifest-root | 2ba501564a45ffa02eb28ed7d5e0a4b42fd1ae135af6d0236c6e71370803e092 |  |
| `SHA256SUMS_NEURAL_UPGRADE.txt` | txt | 9,159 | 70 | lf | utf-8 | 0 | 0 | 143 | ok | manifest-root | 5a0635cb6ee0b31c31dba2cb08c14f25c4632b4717d9663858b40b3bc448a0b2 |  |
| `SHA256SUMS_REPO_INTEGRATION.txt` | txt | 1,540 | 17 | lf | utf-8 | 0 | 0 | 108 | ok | manifest-root | 8850fddde2c3cd0d6ddc05155db3256dbcb4861c3eda0d4c26b1b36c0ec157d9 |  |
| `artifacts_digest.json` | json | 6,827 | 223 | lf | utf-8 | 0 | 0 | 88 | ok | original | f1a58392048904f215b2fde5d2578540580f7355e6d398192ed6a1c608d0d2fc |  |
| `build-receipt.json` | json | 2,715 | 98 | lf | utf-8 | 0 | 0 | 138 | ok | original | 2f07841121c064159092af073f6219fe5db57cb16b6a373cc4ce2584591abbd6 |  |
| `component-run.json` | json | 2,020 | 71 | lf | utf-8 | 0 | 0 | 136 | ok | original | a2cc149f8ad1a3310fd7944ca22b7365f33f435cecc9497e0c7364f7e31b9e4d |  |
| `config.json` | json | 2,347 | 83 | lf | utf-8 | 0 | 0 | 275 | ok | original | 2799a3beb4d930331ed02f50d5cc02fd4659da88b227e0c2178a80bd73d187fc |  |
| `contract/boundary.schema.json` | json | 1,308 | 59 | lf | utf-8 | 0 | 0 | 182 | ok | original | 6e7247e5d3815c30ad2d44271f649990db21e42354c9bbf2a987f0950dae0a11 |  |
| `contract/errors.json` | json | 643 | 18 | lf | utf-8 | 0 | 0 | 104 | ok | original | ba4f699dcd7f6f3e9624883ee2dd4dbd2e2f9525d110815d3dcca39096088e9b |  |
| `decisions.md` | md | 1,970 | 12 | lf | utf-8 | 0 | 0 | 261 | ok | original | 8175bc19a929d172705675ad821ab2e6f90d61d12932a5c81f8164806c0640c8 |  |
| `dossier/README.md` | md | 3,063 | 40 | lf | utf-8 | 0 | 0 | 361 | ok | original | 598572bc64879793f8c466ba133a22567a334efb10a39439fe4b54ff7b966d18 |  |
| `dossier/b03_core.json` | json | 735 | 21 | lf | utf-8 | 0 | 0 | 136 | ok | original | 575319fdbe9ad98f6ea0d7ad505451231ea1a17d663536aa15a7cd5b0dd7fb74 |  |
| `dossier/component-run.json` | json | 2,020 | 71 | lf | utf-8 | 0 | 0 | 136 | ok | original | 3d4b975e67ca4363c3243b3e3e8c8edfe5d0ab287b9b5c1c1ec018347978016f |  |
| `dossier/config.json` | json | 2,347 | 83 | lf | utf-8 | 0 | 0 | 275 | ok | original | 2799a3beb4d930331ed02f50d5cc02fd4659da88b227e0c2178a80bd73d187fc |  |
| `dossier/decisions.md` | md | 1,970 | 12 | lf | utf-8 | 0 | 0 | 261 | ok | original | 8175bc19a929d172705675ad821ab2e6f90d61d12932a5c81f8164806c0640c8 |  |
| `dossier/failure-cards.md` | md | 1,496 | 24 | lf | utf-8 | 0 | 0 | 153 | ok | original | ed90ae704784c48a2140c0099757d2feeee284fe94fa65008c56637740ff1758 |  |
| `dossier/ff_triage.md` | md | 2,720 | 41 | lf | utf-8 | 0 | 0 | 218 | ok | original | 11bb2305a7af1ac8eeaa106dfe1636e2aca6a152743e758c432c876f828fe529 |  |
| `dossier/handoff.md` | md | 1,347 | 18 | lf | utf-8 | 0 | 0 | 317 | ok | original | b380f04a726a90560e8544518d496b5ce6b755c601d3093104af199f144040eb |  |
| `dossier/hardening.md` | md | 1,593 | 15 | lf | utf-8 | 0 | 0 | 188 | ok | original | 57f3cad53e74fdb2144e43dc9c27e40976b6066c9513c0418058ce5c3dab4d7c |  |
| `dossier/limitations.md` | md | 1,774 | 21 | lf | utf-8 | 0 | 0 | 204 | ok | original | 43356c41a23cfdb0a2241f0953ad013e3651148e2bfb11f02dc964f2b454fe6d |  |
| `dossier/mechanism-design.md` | md | 1,921 | 34 | lf | utf-8 | 0 | 0 | 298 | ok | original | f4b092592960f0b20a805f961308b95c87586e0c3c0c7e08f653a5abd6e31eee |  |
| `dossier/next-iteration-plan.md` | md | 1,462 | 15 | lf | utf-8 | 0 | 0 | 240 | ok | original | c58321fa24ab52aa8c9b3398b81781b36f508f698c288764b605bf0697b5009f |  |
| `dossier/phase_0.json` | json | 2,978 | 61 | lf | utf-8 | 0 | 0 | 443 | ok | original | 5ffbd63a8dc9175fe2c0919c4a194d095e783b384b1f77dbd3d17894b4846ab4 |  |
| `dossier/phase_0_report.md` | md | 2,022 | 42 | lf | utf-8 | 0 | 0 | 433 | ok | original | 7692934d44255abdebb609a986e54d85943b1abd72beac7d9b1866d2ba129666 |  |
| `dossier/phase_1.json` | json | 2,708 | 55 | lf | utf-8 | 0 | 0 | 295 | ok | original | 79e2008dc5e0acb6d742fdcd156a9b5d71cfaa771b73fcf841ed4c2fa8b78b3a |  |
| `dossier/phase_1_report.md` | md | 1,946 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | fb81880ffd91ab8a9c0addb38496406b99f39bc20d7615f5b60dc7b2854989c2 |  |
| `dossier/phase_2.json` | json | 2,882 | 55 | lf | utf-8 | 0 | 0 | 443 | ok | original | c81277ed59bf85dfe5c14038c3db5cb2d2c8a55b316e101780ac1cdd00c3876a |  |
| `dossier/phase_2_report.md` | md | 2,024 | 42 | lf | utf-8 | 0 | 0 | 433 | ok | original | 624e2aad110425f5dd0523ff0a1b2568f1c17bec116fcda8565e1c7997c47dae |  |
| `dossier/phase_3.json` | json | 2,657 | 55 | lf | utf-8 | 0 | 0 | 295 | ok | original | 61be854bd964410e2e18ab4c342f5d9a1eaf477a280ab1f49a6215542cbbf1ef |  |
| `dossier/phase_3_report.md` | md | 1,891 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | ee2eeda354bd390de5d27fc1cb0c0a44f7a0d0fe454f102780e2f7394060c443 |  |
| `dossier/phase_4.json` | json | 2,760 | 55 | lf | utf-8 | 0 | 0 | 443 | ok | original | fd8c91256f2ed706f8385991992180fcde1beebe34a39e5bdd7752b1700e3a5b |  |
| `dossier/phase_4_report.md` | md | 1,980 | 42 | lf | utf-8 | 0 | 0 | 433 | ok | original | 88488b455861dcd3b1bc1b811c9c377db6818f20b3f56bd77c9c616732321bb7 |  |
| `dossier/phase_5.json` | json | 2,368 | 57 | lf | utf-8 | 0 | 0 | 186 | ok | original | c0d36530136f7d692b4114e65fb68fc05793d8cba7dc423d2334a3b6d532d996 |  |
| `dossier/phase_5_report.md` | md | 1,729 | 42 | lf | utf-8 | 0 | 0 | 216 | ok | original | 9bcf99055a9a42bf9f1c062406a8e34e221d6462ef2b05dc4e820de5c159cce1 |  |
| `dossier/replay.json` | json | 817 | 30 | lf | utf-8 | 0 | 0 | 113 | ok | original | 9e3d2f3168eaeadf617d1153dd3d2fa817fad6f624f1ceb671a64175962fb177 |  |
| `dossier/replay_baseline.json` | json | 4,151 | 85 | lf | utf-8 | 0 | 0 | 205 | ok | original | 5bf7e7600f28d4b93e61277780bf29ee0ae6dfa89102d4acd26c1df3fced0f58 |  |
| `dossier/report.json` | json | 5,148 | 188 | lf | utf-8 | 0 | 0 | 318 | ok | original | f1757520f61704e964ba8f793ea6bf3645ecb8a2829148110263a1eb62dbe738 |  |
| `dossier/results.md` | md | 4,664 | 45 | lf | utf-8 | 0 | 0 | 506 | ok | original | 1a4949b8be6a163aa74a1fed0eb0e9f690531525e774d4ab349b0f079d324a83 |  |
| `dossier/resume.md` | md | 807 | 17 | lf | utf-8 | 0 | 0 | 192 | ok | original | a81ac3b9e5bad98ae9d035efc5d7a90639c9a8575f3bd75e3c5cfe6006ba62b5 |  |
| `dossier/rollback-register.md` | md | 868 | 9 | lf | utf-8 | 0 | 0 | 255 | ok | original | a7aafcf355d7189945fecc4c9570b138f73687df584025ec275c7913ac71bf51 |  |
| `dossier/spec-scope.md` | md | 3,830 | 43 | lf | utf-8 | 0 | 0 | 280 | ok | original | e053e51f38155847b7ef0f3aa20fc455fdec8c85154396ab7a34de4f27d44ac3 |  |
| `dossier/task-evidence.md` | md | 19,976 | 120 | lf | utf-8 | 0 | 0 | 287 | ok | original | 24e9b6da6f6a45d5f06752573004c31e5330afafd3b8ce5812172507899c11f2 |  |
| `dossier/threat-model.md` | md | 1,960 | 14 | lf | utf-8 | 0 | 0 | 264 | ok | original | e27915b257a689abdcd10baefd4e3aafb25ac2167d14126a60ab7868cb803e1d |  |
| `failure-cards.md` | md | 1,496 | 24 | lf | utf-8 | 0 | 0 | 153 | ok | original | ed90ae704784c48a2140c0099757d2feeee284fe94fa65008c56637740ff1758 |  |
| `ff_triage.md` | md | 2,720 | 41 | lf | utf-8 | 0 | 0 | 218 | ok | original | 11bb2305a7af1ac8eeaa106dfe1636e2aca6a152743e758c432c876f828fe529 |  |
| `fixtures/expected.jsonl` | jsonl | 6,448 | 20 | lf | utf-8 | 0 | 0 | 322 | ok | original | 8a37caad4e95905404ff6cdfcd449c9e2cfe7177da1f82834ad5569782dac1b9 |  |
| `handoff.md` | md | 1,347 | 18 | lf | utf-8 | 0 | 0 | 317 | ok | original | b380f04a726a90560e8544518d496b5ce6b755c601d3093104af199f144040eb |  |
| `hardening.md` | md | 1,593 | 15 | lf | utf-8 | 0 | 0 | 188 | ok | original | 57f3cad53e74fdb2144e43dc9c27e40976b6066c9513c0418058ce5c3dab4d7c |  |
| `limitations.md` | md | 1,774 | 21 | lf | utf-8 | 0 | 0 | 204 | ok | original | 43356c41a23cfdb0a2241f0953ad013e3651148e2bfb11f02dc964f2b454fe6d |  |
| `logs/preflight.log` | log | 1,025 | 8 | crlf | utf-8 | 0 | 0 | 310 | ok | original | 62ad1e00ed62e48c4b2e74a66d6093d17576a4f7c5ca188348a1840b73cf7d5a |  |
| `logs/pytest.log` | log | 302 | 3 | crlf | utf-8 | 0 | 0 | 199 | ok | original | 68d4b2152f901efc2cf047f7f903bea573d6afa6045fe6bcf75a83a8d0b68576 |  |
| `logs/replay.log` | log | 1,703 | 10 | mixed | utf-8 | 0 | 0 | 269 | warning | original | a82fc1d73a4d8b872e145ba44317f3b4905b8adf473a71804047cb62ffb7c527 | mixed line endings (CRLF/LF/CR) |
| `logs/reports.log` | log | 791 | 7 | mixed | utf-8 | 0 | 0 | 199 | warning | original | 701ab99d351a165d61725f9920b92a0a255acdbc0f1d04d613a855d03b0712dc | mixed line endings (CRLF/LF/CR) |
| `logs/run.log` | log | 809 | 5 | crlf | utf-8 | 0 | 0 | 260 | ok | original | e7f57853fcdcadab06cecfa3c8472a5c7431a7b94b7f2d89bddac1472f7fc7b9 |  |
| `mechanism-design.md` | md | 1,921 | 34 | lf | utf-8 | 0 | 0 | 298 | ok | original | f4b092592960f0b20a805f961308b95c87586e0c3c0c7e08f653a5abd6e31eee |  |
| `neural_research_kits/INTEGRATION_MATRIX.md` | md | 5,233 | 31 | lf | utf-8 | 0 | 0 | 344 | ok | integration | c517a98246c85654c64ffe2f0c06d2773e45b13f42ddfc0c64b91710b554e003 |  |
| `neural_research_kits/PROVENANCE.md` | md | 9,740 | 152 | lf | utf-8 | 0 | 0 | 172 | ok | integration | d74a2bcb7c6c0636b5059dd33310fdac140eefa8b302765ff7adbeb8d0139c2b |  |
| `neural_research_kits/README.md` | md | 7,101 | 145 | lf | utf-8 | 0 | 0 | 147 | ok | integration | 84b18d3fc147829c0c105e723e625d5190b0cee8753149d4935e37808ac42319 |  |
| `neural_research_kits/__init__.py` | py | 1,782 | 58 | lf | utf-8 | 0 | 0 | 85 | ok | integration | 91963a62ce8448a8cea3cd82cd917161b972d2269d0cfb077c6de056165a7c60 |  |
| `neural_research_kits/__main__.py` | py | 5,657 | 140 | lf | utf-8 | 0 | 0 | 109 | ok | integration | c2b0c64571d1b3ad2929314f69a954de2ba7bdab5ea492f639dbeb9a198329bc |  |
| `neural_research_kits/affine.py` | py | 11,705 | 329 | lf | utf-8 | 0 | 0 | 98 | ok | integration | 867371cfd9a32dfe6261d98071ea44ca08a93e0f6853a00d6356d16d0d0f25c8 |  |
| `neural_research_kits/audit.py` | py | 40,466 | 842 | lf | utf-8 | 0 | 0 | 318 | ok | integration | 99c2bcd4fe772676329e6acb38e2ad028f308176b968cae688c8e78f05285f33 |  |
| `neural_research_kits/bindings.py` | py | 7,527 | 176 | lf | utf-8 | 0 | 0 | 116 | ok | integration | a0e3470a6bc3d067eded62cf0d044416e0bc52518c3058bec598f3a4db4aefd5 |  |
| `neural_research_kits/runner.py` | py | 20,341 | 466 | lf | utf-8 | 0 | 0 | 105 | ok | integration | 5ee8fbfcc56c6d6dd359bebc5de7987b24f03a16560770d0feece4c92aea5d2a |  |
| `next-iteration-plan.md` | md | 1,462 | 15 | lf | utf-8 | 0 | 0 | 240 | ok | original | c58321fa24ab52aa8c9b3398b81781b36f508f698c288764b605bf0697b5009f |  |
| `preflight/report.json` | json | 5,148 | 188 | lf | utf-8 | 0 | 0 | 318 | ok | original | f1757520f61704e964ba8f793ea6bf3645ecb8a2829148110263a1eb62dbe738 |  |
| `qualification/b03_core.json` | json | 735 | 21 | lf | utf-8 | 0 | 0 | 136 | ok | original | 575319fdbe9ad98f6ea0d7ad505451231ea1a17d663536aa15a7cd5b0dd7fb74 |  |
| `registry/anchors.json` | json | 32,509 | 1077 | lf | utf-8 | 0 | 0 | 137 | ok | original | 21cd8dc5087d300830848e3e2d09ff90438d7dac69f76e4414f19f1f123c8966 |  |
| `registry/source-register.md` | md | 7,032 | 44 | lf | utf-8 | 0 | 0 | 272 | ok | original | 75b62296578d0f590bccc0e1e5ebc4f13cbc928ab83f8cd45f9166ede806ac5a |  |
| `registry/sources.jsonl` | jsonl | 12,536 | 31 | lf | utf-8 | 0 | 0 | 550 | ok | original | 0d0f67ad456d75c3bd02fdea88bec3207b39ea3540459ca5486379a0b78048ef |  |
| `results.md` | md | 4,664 | 45 | lf | utf-8 | 0 | 0 | 506 | ok | original | 1a4949b8be6a163aa74a1fed0eb0e9f690531525e774d4ab349b0f079d324a83 |  |
| `resume.md` | md | 807 | 17 | lf | utf-8 | 0 | 0 | 192 | ok | original | a81ac3b9e5bad98ae9d035efc5d7a90639c9a8575f3bd75e3c5cfe6006ba62b5 |  |
| `rollback-register.md` | md | 868 | 9 | lf | utf-8 | 0 | 0 | 255 | ok | original | a7aafcf355d7189945fecc4c9570b138f73687df584025ec275c7913ac71bf51 |  |
| `spec-scope.md` | md | 3,830 | 43 | lf | utf-8 | 0 | 0 | 280 | ok | original | e053e51f38155847b7ef0f3aa20fc455fdec8c85154396ab7a34de4f27d44ac3 |  |
| `src/preflight_b03.py` | py | 385 | 10 | lf | utf-8 | 0 | 0 | 91 | ok | original | d6dd64452faa889c77048d832201a4877f1af53e97609d0c89a7a1f2c9977ccc |  |
| `src/replay_b03.py` | py | 557 | 13 | lf | utf-8 | 0 | 0 | 91 | ok | original | 0a362290245d5bc9d77d20fe4f91f5fe0446ffbb69137c84d36cf79d9afbd3f1 |  |
| `src/run_b03.py` | py | 399 | 10 | lf | utf-8 | 0 | 0 | 102 | ok | original | 52ba3dff0908fc75b53a66d605a8f8bb0a33f2d9dda01c567c5bdf26007d12ab |  |
| `src/write_reports_b03.py` | py | 380 | 10 | lf | utf-8 | 0 | 0 | 90 | ok | original | 517bd0955cabb094355acc90e5af6bf094b56f9bee7d725ca4f5aeffe4605414 |  |
| `task-evidence.md` | md | 19,976 | 120 | lf | utf-8 | 0 | 0 | 287 | ok | original | 24e9b6da6f6a45d5f06752573004c31e5330afafd3b8ce5812172507899c11f2 |  |
| `tests/test_b03.py` | py | 5,232 | 130 | lf | utf-8 | 0 | 0 | 149 | ok | original | 66b486c952575c1a19336d01ae13820c174062d10ec7c66635b09aec79e4ade6 |  |
| `tests/test_neural_kits.py` | py | 19,954 | 502 | lf | utf-8 | 0 | 0 | 106 | ok | integration | 2e9f515fa03bfeea07b097cc4f2e7a7965c6b461470bf8884fcf28283a352a05 |  |
| `threat-model.md` | md | 1,960 | 14 | lf | utf-8 | 0 | 0 | 264 | ok | original | e27915b257a689abdcd10baefd4e3aafb25ac2167d14126a60ab7868cb803e1d |  |
| `upgrades/neural_research_kits/ABILITY_REPORT.md` | md | 6,290 | 60 | lf | utf-8 | 0 | 0 | 322 | ok | sidecar-root, sidecar-inner | 51d654c0552a474b041f6a80a742bb3524fde4cc49298d3809beb6d175810c00 |  |
| `upgrades/neural_research_kits/PERFORMANCE_REPORT.md` | md | 1,225 | 21 | lf | utf-8 | 0 | 0 | 97 | ok | sidecar-root, sidecar-inner | 6e535eaf1669fba4a40b54d98afee3f5048b54ed0d80a2af3a0274517a1e5739 |  |
| `upgrades/neural_research_kits/README.md` | md | 3,001 | 57 | lf | utf-8 | 0 | 0 | 94 | ok | sidecar-root, sidecar-inner | 83ab55b3ba9d8f6bc7bbd1ec0843fac9b2becde5dffb7a583641b7787ba370c3 |  |
| `upgrades/neural_research_kits/SHA256SUMS_UPGRADE.txt` | txt | 6,916 | 68 | lf | utf-8 | 0 | 0 | 113 | ok | sidecar-root | 9c8b9b9fdb461475ad89c243e2b7ee408553c0cd0faa24faf83d666e59a41fdb |  |
| `upgrades/neural_research_kits/apply_kits.js` | js | 22,693 | 605 | lf | utf-8 | 0 | 0 | 114 | ok | sidecar-root, sidecar-inner | ff64da4aaaa4dbb44a6e0ca97c85b63fe70e5759991d39a58069e5ed0afe4817 |  |
| `upgrades/neural_research_kits/apply_kits.py` | py | 27,996 | 616 | lf | utf-8 | 0 | 0 | 198 | warning | sidecar-root, sidecar-inner | 3449fcfa49fda5973d87da2930275852a48cc5be75622eb47ea5dea618a91428 | line 176: use of exec() |
| `upgrades/neural_research_kits/kit_application.json` | json | 12,233 | 527 | lf | utf-8 | 0 | 0 | 100 | ok | sidecar-root, sidecar-inner | 1e38bf92aed3fa4faeb8121fff21ad10ef81aee706b720cbfa6833cec673cfed |  |
| `upgrades/neural_research_kits/performance_report.json` | json | 1,203 | 42 | lf | utf-8 | 0 | 0 | 95 | ok | sidecar-root, sidecar-inner | 0bd835d3888ebf00c3d599ec58dc18595904b18c1198c1588a70e3222c450f16 |  |
| `upgrades/neural_research_kits/upgrade_results.json` | json | 11,923 | 512 | lf | utf-8 | 0 | 0 | 114 | ok | sidecar-root, sidecar-inner | ccbb68512637c1c47b45464f32c7043afe4a95e64bb827377c7eea7172aca07d |  |
| `upgrades/neural_research_kits/vendor/K01_Formula_Neural/README.md` | md | 4,184 | 46 | lf | utf-8 | 0 | 0 | 583 | ok | sidecar-root, sidecar-inner | a2a94305a87620d59bf2671728af88b08c31fd07b818100f896d54c691d361eb |  |
| `upgrades/neural_research_kits/vendor/K01_Formula_Neural/network.js` | js | 12,495 | 279 | crlf | utf-8 | 0 | 0 | 197 | ok | sidecar-root, sidecar-inner | 7ba5d9120d5df516d82913daaef0bc467e89160d2f8a58c8252526331b033b97 |  |
| `upgrades/neural_research_kits/vendor/K02_Sentence_Network/README.md` | md | 3,878 | 45 | lf | utf-8 | 0 | 0 | 435 | ok | sidecar-root, sidecar-inner | 9893dad4b80a8752efd581a04ac7a1b3903d639fc76169821680183babc80395 |  |
| `upgrades/neural_research_kits/vendor/K02_Sentence_Network/fabric.js` | js | 10,672 | 207 | crlf | utf-8 | 0 | 0 | 240 | ok | sidecar-root, sidecar-inner | f4571ddc79fa6507a6ab65946872573568583b0dce2a0e35e87d1ebad97fbd10 |  |
| `upgrades/neural_research_kits/vendor/K03_Event_Memory/README.md` | md | 6,604 | 74 | lf | utf-8 | 0 | 0 | 584 | ok | sidecar-root, sidecar-inner | 1df988af1ea0d3d772d631ceef511588a539fe506d731a0f89988afd6e60941e |  |
| `upgrades/neural_research_kits/vendor/K03_Event_Memory/circuits.json` | json | 27,051 | 1976 | lf | utf-8 | 0 | 0 | 25 | ok | sidecar-root, sidecar-inner | d32fd7ecb505295ca83e92e321f95325daa1c27aa81dd5b7b2ba0344b5fc50d8 |  |
| `upgrades/neural_research_kits/vendor/K03_Event_Memory/events.js` | js | 7,174 | 150 | lf | utf-8 | 0 | 0 | 136 | ok | sidecar-root, sidecar-inner | 878cc77e429cf37d877c465f3f468612e1ca410870a0a18fe6174117d14b7b22 |  |
| `upgrades/neural_research_kits/vendor/K03_Event_Memory/world.js` | js | 2,324 | 47 | lf | utf-8 | 0 | 0 | 140 | ok | sidecar-root, sidecar-inner | fb60f99ef3f37f77e8550629b1486544573bf3bacfba94fef753533b0b555646 |  |
| `upgrades/neural_research_kits/vendor/K04_Neural_Memory_Discovery/README.md` | md | 5,039 | 53 | lf | utf-8 | 0 | 0 | 515 | ok | sidecar-root, sidecar-inner | fdfb1eab305130a5b402c2534e1d7dd72d939400e15e311138e19a793b60f995 |  |
| `upgrades/neural_research_kits/vendor/K04_Neural_Memory_Discovery/answers.js` | js | 915 | 24 | lf | utf-8 | 0 | 0 | 102 | ok | sidecar-root, sidecar-inner | 879b51eacc3883042b38c29120125de781a1444e32019efd952231e792b1b093 |  |
| `upgrades/neural_research_kits/vendor/K04_Neural_Memory_Discovery/compile.js` | js | 5,426 | 130 | lf | utf-8 | 0 | 0 | 109 | ok | sidecar-root, sidecar-inner | c409bae5fd934373a7ec5ff6d6ed00fe401f2747d86af3c22cd87dae19f0a189 |  |
| `upgrades/neural_research_kits/vendor/K04_Neural_Memory_Discovery/graphs.json` | json | 231,392 | 16838 | lf | utf-8 | 0 | 0 | 25 | ok | sidecar-root, sidecar-inner | 32f295aab0e8998ecf419eae37ff0cf214b31259fc6d67ea8355fc2801b778ab |  |
| `upgrades/neural_research_kits/vendor/K04_Neural_Memory_Discovery/learn.js` | js | 3,425 | 89 | lf | utf-8 | 0 | 0 | 91 | ok | sidecar-root, sidecar-inner | c1b27991060746780bde7b081462a422f2a5303ef3965ad64990a866817c3b4c |  |
| `upgrades/neural_research_kits/vendor/K05_Neural_Memory/README.md` | md | 5,889 | 56 | lf | utf-8 | 0 | 0 | 674 | ok | sidecar-root, sidecar-inner | 417d9f958016568641adf6c0312ec2ec2357063def3808b660e66b2410feb1ff |  |
| `upgrades/neural_research_kits/vendor/K05_Neural_Memory/network.js` | js | 11,873 | 271 | crlf | utf-8 | 0 | 0 | 169 | ok | sidecar-root, sidecar-inner | 4cd3b92b2ccb2978c38d6043a3625d6c727aa6ced712820f1a4153dac672a2a5 |  |
| `upgrades/neural_research_kits/vendor/K05_Neural_Memory/results.json` | json | 5,717 | 334 | lf | utf-8 | 0 | 0 | 37 | ok | sidecar-root, sidecar-inner | ce87fb5cd17a0b6fe389cf336b4e14ad639784019c953e9f1086888827131261 |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/README.md` | md | 5,918 | 58 | lf | utf-8 | 0 | 0 | 464 | ok | sidecar-root, sidecar-inner | 659a76cba5dd66eea9cf9cc9e1f1d7fba3e5665f641dd499d57c8d1bea27ba1e |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/compile.js` | js | 5,426 | 130 | lf | utf-8 | 0 | 0 | 109 | ok | sidecar-root, sidecar-inner | c409bae5fd934373a7ec5ff6d6ed00fe401f2747d86af3c22cd87dae19f0a189 |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/model.json` | json | 83,782 | 6734 | lf | utf-8 | 0 | 0 | 25 | ok | sidecar-root, sidecar-inner | 4c9f33c83bd7dcad097bfe9f8119bef100781fd7022626b07c30bbcd375eeed6 |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/network.js` | js | 2,371 | 45 | lf | utf-8 | 0 | 0 | 101 | ok | sidecar-root, sidecar-inner | 66291c060eaaf3328e2ad5ee77f9b5f4f635122cf2a283881afe38b3bdbe32fc |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/reader.js` | js | 5,015 | 104 | lf | utf-8 | 0 | 0 | 191 | ok | sidecar-root, sidecar-inner | 10189c621f6952544e0ca4214c60dba4deae80102c53ac9635c32cff5734c6b0 |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/scenes.json` | json | 1,411 | 114 | lf | utf-8 | 0 | 0 | 13 | ok | sidecar-root, sidecar-inner | 0298e454494e6fc7ffa460fddb663d92dd2b8b9cd761763636f2145b6f235424 |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/test-questions.json` | json | 40,889 | 2972 | lf | utf-8 | 0 | 0 | 73 | ok | sidecar-root, sidecar-inner | 8bd8f9ee3aba84f928ce0d09034a6df4797470b074a954f15a824662505b0111 |  |
| `upgrades/neural_research_kits/vendor/K07_Neural_Action/README.md` | md | 5,687 | 50 | lf | utf-8 | 0 | 0 | 431 | ok | sidecar-root, sidecar-inner | 7836fb9b3c5cfb1fc2fc851c1b93f976fcee08286d42518071b2dd0e030281a1 |  |
| `upgrades/neural_research_kits/vendor/K07_Neural_Action/action-model.json` | json | 8,095 | 857 | lf | utf-8 | 0 | 0 | 25 | ok | sidecar-root, sidecar-inner | e9812082ac21faa26a75137934154e9477e70750dfb3a13452689bc234d6a849 |  |
| `upgrades/neural_research_kits/vendor/K07_Neural_Action/actions.js` | js | 5,913 | 124 | lf | utf-8 | 0 | 0 | 185 | ok | sidecar-root, sidecar-inner | d11696688e09c76976ca0816e68bf3db0df63f9da7b6558b5f6e4aec700d8fab |  |
| `upgrades/neural_research_kits/vendor/K07_Neural_Action/examples.json` | json | 3,908 | 326 | lf | utf-8 | 0 | 0 | 44 | ok | sidecar-root, sidecar-inner | 50179dbd8f2c3ea8fee11fe8266aca25f588005aeff5434aab3ee19e794424f9 |  |
| `upgrades/neural_research_kits/vendor/K07_Neural_Action/teacher.js` | js | 2,388 | 54 | crlf | utf-8 | 0 | 0 | 127 | ok | sidecar-root, sidecar-inner | 62ab7293901db710b782793bd4f98aa22d1f496d92bb12bf4943c895951f684f |  |
| `upgrades/neural_research_kits/vendor/K08_Neural_Connection/README.md` | md | 6,173 | 49 | lf | utf-8 | 0 | 0 | 465 | ok | sidecar-root, sidecar-inner | 6d3d95a6844293fb6ee1d5e0833e47d6e313553ed5b19a3e43e08c786cca8d81 |  |
| `upgrades/neural_research_kits/vendor/K08_Neural_Connection/discover.js` | js | 5,043 | 116 | crlf | utf-8 | 0 | 0 | 115 | ok | sidecar-root, sidecar-inner | 31706d5747c827ac593ac9b4f5f7a2213a09b39b6f6c934c0402d505cfe585b3 |  |
| `upgrades/neural_research_kits/vendor/K08_Neural_Connection/graph.js` | js | 2,922 | 63 | lf | utf-8 | 0 | 0 | 165 | ok | sidecar-root, sidecar-inner | 2ce5525cdfa47775e2f20d1cc95babea6cf04cdf96e56246b5d5f79fed90ba7a |  |
| `upgrades/neural_research_kits/vendor/K08_Neural_Connection/model.json` | json | 5,352 | 463 | lf | utf-8 | 0 | 0 | 30 | ok | sidecar-root, sidecar-inner | 524ca681b1db3943a0374d75aa698063d2a504ea4d556ce7da9788d7e57e0891 |  |
| `upgrades/neural_research_kits/vendor/K08_Neural_Connection/scenes.js` | js | 1,476 | 26 | crlf | utf-8 | 0 | 0 | 128 | ok | sidecar-root, sidecar-inner | 613d8bd7063c50f12ab4d5af51143a1dc0dbbcceeee74fe54365dc82ebc8eb40 |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/README.md` | md | 5,369 | 92 | lf | utf-8 | 0 | 0 | 408 | ok | sidecar-root, sidecar-inner | 9c2188a0a505f7f4532407e06a646b8f7346c88816a4fe80d98fd2cc83d5afe0 |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/discover.js` | js | 5,043 | 116 | crlf | utf-8 | 0 | 0 | 115 | ok | sidecar-root, sidecar-inner | 31706d5747c827ac593ac9b4f5f7a2213a09b39b6f6c934c0402d505cfe585b3 |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/graph.js` | js | 2,922 | 63 | lf | utf-8 | 0 | 0 | 165 | ok | sidecar-root, sidecar-inner | 2ce5525cdfa47775e2f20d1cc95babea6cf04cdf96e56246b5d5f79fed90ba7a |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/model.json` | json | 9,490 | 815 | lf | utf-8 | 0 | 0 | 52 | ok | sidecar-root, sidecar-inner | cdbdb8d888011fd6ee306da8be9ffc197994ce1c3ade7bbaeae6ed17de146ef1 |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/recurrent.js` | js | 5,040 | 104 | crlf | utf-8 | 0 | 0 | 124 | ok | sidecar-root, sidecar-inner | a1a24a1f297e78eb85ce99d87a7ee01cef20e75f7e226bd3f6f72e029488929c |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/share.js` | js | 2,397 | 60 | lf | utf-8 | 0 | 0 | 112 | ok | sidecar-root, sidecar-inner | 002557e782912e9e844a7c32765c1e20f1345dedc2ef1f82e53d2521bcbda657 |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/shared.json` | json | 5,889 | 590 | lf | utf-8 | 0 | 0 | 23 | ok | sidecar-root, sidecar-inner | 17d202a658d482422b0c5ea93941f3bf5548bbed527ac3c09ce9cadcf50db680 |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/README.md` | md | 6,162 | 92 | lf | utf-8 | 0 | 0 | 586 | ok | sidecar-root, sidecar-inner | b2854d02204a27444f22944f146f3fc942bed20b947a6981a52f9dc9802bfadf |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/clear.json` | json | 11,214 | 1136 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 33b337fce57d146f2d1dbe7aae0502c2ee995cf50a2ded773bca7b3247932331 |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/moved.json` | json | 8,999 | 911 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 4eac70e0efb33e0e9e31a0cad37df6133fc3bf86acb75e7e29646aa9bb0c6f26 |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/original.json` | json | 8,847 | 895 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 63f7f5359f36ebbaba01e1c683abae0ae5b205796aa0bfd2d02952cad857fd6d |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/pair.json` | json | 10,302 | 1043 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 09b271c4eb51f497afdd4cb0f5e9e19bf070da3565cda01104c538eb8992ba2d |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/rare.json` | json | 23,497 | 2388 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 2dd7b7a490d52ab8c923fc83c8f89266d8103bca9f5f0f425050bb5b4cd40c5a |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/runtime.js` | js | 1,626 | 33 | crlf | utf-8 | 0 | 0 | 131 | ok | sidecar-root, sidecar-inner | 4b738918fb87424b043a410f08cc6b16f6ffd77a5c4e75e6dd9f96e57f2a58e3 |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/xor.json` | json | 11,432 | 1159 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 17024f7d4e0d5fa28427edb18e3e5c8a066043734d1eb0b41107c1f96341c4be |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/README.md` | md | 5,683 | 80 | lf | utf-8 | 0 | 0 | 500 | ok | sidecar-root, sidecar-inner | c809a11bb2885aab4da1f94889afb26045af47c1427963791b5e8c8bed3ae034 |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/base-model.json` | json | 5,352 | 463 | lf | utf-8 | 0 | 0 | 30 | ok | sidecar-root, sidecar-inner | 524ca681b1db3943a0374d75aa698063d2a504ea4d556ce7da9788d7e57e0891 |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/expand.js` | js | 3,255 | 73 | crlf | utf-8 | 0 | 0 | 92 | ok | sidecar-root, sidecar-inner | a196cbee74349e83c65e117a68f1a9c291c83fd759a5552c276aae053129d18c |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/learner.js` | js | 4,934 | 109 | crlf | utf-8 | 0 | 0 | 137 | ok | sidecar-root, sidecar-inner | 42f878abb3945b4df7bf158e5b06778dbe53a1d8b2e85a41ef10be63056c3a68 |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/network.js` | js | 4,978 | 103 | lf | utf-8 | 0 | 0 | 132 | ok | sidecar-root, sidecar-inner | c39620de03f992c0b0d31edcfbe7ba61c98e53699d07534448fe8e25656bc9d1 |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/thrice.json` | json | 6,659 | 669 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | b409e0cdfeccf94070671fb4cad15d5e0d3b08228972ed09b1a53ee66e1f3abb |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/twice.json` | json | 5,961 | 597 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 598866f1aab0ebf8b9868965e8908036a2c8e40039ad9a571930a6ebf78661c7 |  |
| `upgrades/neural_research_kits/vendor/K12_Ownership_Neural/README.md` | md | 6,209 | 77 | lf | utf-8 | 0 | 0 | 567 | ok | sidecar-root, sidecar-inner | 8ea4e201a82baf93ab974e1b78136808c6c77ad584764a82f9da1174b89f539c |  |
| `upgrades/neural_research_kits/vendor/K12_Ownership_Neural/claim.json` | json | 149,231 | 9798 | lf | utf-8 | 0 | 0 | 27 | ok | sidecar-root, sidecar-inner | 370d11c1951ad9397dad86f83e6b35930eddc07222b9c4b67b99f9494c6e642a |  |
| `upgrades/neural_research_kits/vendor/K12_Ownership_Neural/model.json` | json | 146,875 | 9641 | lf | utf-8 | 0 | 0 | 27 | ok | sidecar-root, sidecar-inner | 445bb2080f249803fc73d0bdb99ebc531e40e7d69c9f0714788038712e147eb6 |  |
| `upgrades/neural_research_kits/vendor/K12_Ownership_Neural/runtime.js` | js | 4,859 | 98 | crlf | utf-8 | 0 | 0 | 144 | ok | sidecar-root, sidecar-inner | 2017d66ae3a56eed0e1e5e279aad6607550a9785ab7422953f9b8af1719259a3 |  |
| `upgrades/neural_research_kits/vendor/vendor_manifest.json` | json | 19,435 | 482 | lf | utf-8 | 0 | 0 | 115 | ok | sidecar-root, sidecar-inner | 031c4067075ec7464202c1eb6b6bb892cb20ad9fb7b3abd71b55bb01305d3ad9 |  |
| `validation/phase_0.json` | json | 2,978 | 61 | lf | utf-8 | 0 | 0 | 443 | ok | original | 5ffbd63a8dc9175fe2c0919c4a194d095e783b384b1f77dbd3d17894b4846ab4 |  |
| `validation/phase_0_report.md` | md | 2,022 | 42 | lf | utf-8 | 0 | 0 | 433 | ok | original | 7692934d44255abdebb609a986e54d85943b1abd72beac7d9b1866d2ba129666 |  |
| `validation/phase_1.json` | json | 2,708 | 55 | lf | utf-8 | 0 | 0 | 295 | ok | original | 79e2008dc5e0acb6d742fdcd156a9b5d71cfaa771b73fcf841ed4c2fa8b78b3a |  |
| `validation/phase_1_report.md` | md | 1,946 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | fb81880ffd91ab8a9c0addb38496406b99f39bc20d7615f5b60dc7b2854989c2 |  |
| `validation/phase_2.json` | json | 2,882 | 55 | lf | utf-8 | 0 | 0 | 443 | ok | original | c81277ed59bf85dfe5c14038c3db5cb2d2c8a55b316e101780ac1cdd00c3876a |  |
| `validation/phase_2_report.md` | md | 2,024 | 42 | lf | utf-8 | 0 | 0 | 433 | ok | original | 624e2aad110425f5dd0523ff0a1b2568f1c17bec116fcda8565e1c7997c47dae |  |
| `validation/phase_3.json` | json | 2,657 | 55 | lf | utf-8 | 0 | 0 | 295 | ok | original | 61be854bd964410e2e18ab4c342f5d9a1eaf477a280ab1f49a6215542cbbf1ef |  |
| `validation/phase_3_report.md` | md | 1,891 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | ee2eeda354bd390de5d27fc1cb0c0a44f7a0d0fe454f102780e2f7394060c443 |  |
| `validation/phase_4.json` | json | 2,760 | 55 | lf | utf-8 | 0 | 0 | 443 | ok | original | fd8c91256f2ed706f8385991992180fcde1beebe34a39e5bdd7752b1700e3a5b |  |
| `validation/phase_4_report.md` | md | 1,980 | 42 | lf | utf-8 | 0 | 0 | 433 | ok | original | 88488b455861dcd3b1bc1b811c9c377db6818f20b3f56bd77c9c616732321bb7 |  |
| `validation/phase_5.json` | json | 2,368 | 57 | lf | utf-8 | 0 | 0 | 186 | ok | original | c0d36530136f7d692b4114e65fb68fc05793d8cba7dc423d2334a3b6d532d996 |  |
| `validation/phase_5_report.md` | md | 1,729 | 42 | lf | utf-8 | 0 | 0 | 216 | ok | original | 9bcf99055a9a42bf9f1c062406a8e34e221d6462ef2b05dc4e820de5c159cce1 |  |
| `validation/replay.json` | json | 817 | 30 | lf | utf-8 | 0 | 0 | 113 | ok | original | 9e3d2f3168eaeadf617d1153dd3d2fa817fad6f624f1ceb671a64175962fb177 |  |
| `validation/replay_baseline.json` | json | 4,151 | 85 | lf | utf-8 | 0 | 0 | 205 | ok | original | 5bf7e7600f28d4b93e61277780bf29ee0ae6dfa89102d4acd26c1df3fced0f58 |  |
| `verification/replay/run1/digest.json` | json | 274 | 9 | lf | utf-8 | 0 | 0 | 88 | ok | original | c6a8c18ef3aba64e0267bc750c6c354b3d6b675dcf27feb9ef2f4ee1da0433f2 |  |
| `verification/replay/run2/digest.json` | json | 274 | 9 | lf | utf-8 | 0 | 0 | 88 | ok | original | a724dc6ab34ee4598132cf59aad7a2688acb230d2a8f3d359a077051b63a1893 |  |
| `verification/replay/run3/digest.json` | json | 274 | 9 | lf | utf-8 | 0 | 0 | 88 | ok | original | 03f2c5b5132793d348f7910410d2f58deba69c1f25e50eb5e9c0d868c9a88d03 |  |
