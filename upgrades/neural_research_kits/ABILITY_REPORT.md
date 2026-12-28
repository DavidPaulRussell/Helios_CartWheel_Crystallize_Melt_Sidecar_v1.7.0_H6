# Neural Research Kit Ability Report - B03_Helios_CartWheel_Crystallize_Melt_Sidecar

This build location received the deterministic offline neural research-kit upgrade layer.
The layer vendors the 12 supplied research-kit runtimes and applies each kit to build-derived
inputs, checking exact kit invariants, reference outputs or teacher parity. No external
services, network calls, LLM APIs or third-party packages are used.

## Result

- Kits applied and verified: **12/12 PASS** (failed: 0)
- Kit adapter output SHA-256: `1e38bf92aed3fa4faeb8121fff21ad10ef81aee706b720cbfa6833cec673cfed`
- Vendor files integrity-verified: **59/59** across 12 kits
- Original build files verified against original `SHA256SUMS.txt`: **87 checked, 0 mismatched, 0 missing**
- Fixture records bound to deterministic input stream: 20 (fixture SHA-256 `8a37caad4e95905404ff6cdfcd449c9e2cfe7177da1f82834ad5569782dac1b9`)
- Node kit-suite runtime on this host: 1160.3 ms (recorded in `performance_report.json` only)

## Applied kits

| Kit ID | Source kit | Experiment | Status | Checks | Capability | Applied output (truncated; full witness in `kit_application.json`) |
|---|---|---|---|---:|---|---|
| K01_Formula_Neural | Formula-Neural-Research-Kit | Experiment-02 | PASS | 4 | Exact integer polynomial compilation to square/linear neural arithmetic | `{"formula":"-1*x*y + 1*y*z + 9*z - 8","inputs":[5,15,3],"output":-11,"expected_exact_integer":-11,"neurons":4,"trace":["xy = (400 \u2212 100) / 4 = 75","yz =...` |
| K02_Sentence_Network | Sentence-Network-Kit | Experiment-03 | PASS | 7 | Sentence parsing, classification and committed transition memory | `{"phrase":"no longer carried by","expected_label":2,"classified_label":2,"encoder_consistent":true,"transition_label":0,"transition_rank":1,"committed_equals...` |
| K03_Event_Memory | Event-Memory-Research-Kit | Experiment-05 | PASS | 2 | Learned event circuits and reversible/gated event application | `{"verb":"retrieves","destination":"atlas","item":"key","event":{"verb":"retrieves","item":"key","dest":"atlas","when":null},"before":[[0,0],[1,1],[0,1]],"aft...` |
| K04_Neural_Memory_Discovery | Neural-Memory-Discovery-Kit | Experiment-07 | PASS | 3 | Compiled memory-question circuit with exact historical scan parity | `{"history":"........LE","final_state_code":14,"joint_circuit_answer":22,"independent_scan_answer":22,"parity":true,"selected_questions":[0,1,2,3,4]}` |
| K05_Neural_Memory | Neural-Memory-Research-Kit | Neural-Memory | PASS | 4 | Rank-limited recurrent memory with read/write association recall | `{"story":"Key moves into pouch. Safe contains pouch.","focus":"key","hops":2,"answer_index":2,"answer_name":"safe","names":["key","pouch","safe"],"reference_...` |
| K06_Question_Circuit | Question-Circuit-Kit | Experiment-08 | PASS | 5 | Question route selection and calibrated reader network evaluation | `{"question":"Is it false that the coin has ever been listed in Cedar?","selected_route":[1,2,1,1],"expected_route":[1,2,1,1],"world_index":1,"network_answer"...` |
| K07_Neural_Action | Neural-Action-Kit | Experiment-09 | PASS | 4 | Board action parsing, learned action evaluation and teacher parity | `{"taught_lesson":"Delta was copied by Cedar.","taught_replay_exact":true,"board":{"atlas":[0,1,1],"beacon":[1,1,1],"cedar":[0,0,0],"delta":[0,0,0]},"sentence...` |
| K08_Neural_Connection | Neural-Connection-Kit | Experiment-10 | PASS | 8 | Compiled connection graph evaluation with scene-teacher parity | `{"boards_tested":8,"all_exact_teacher_parity":true,"witness":{"board":2104,"predicted":2104,"expected":2104},"pairs":[{"board":2104,"predicted":2104,"expecte...` |
| K09_Memory_Growth | Neural-Memory-Growth-Kit | Experiment-11 | PASS | 11 | Recurrent memory-growth graph and shared-transfer evaluation | `{"known_final_boards":[2,3,2,3],"known_finals":[{"board":2,"state":0},{"board":3,"state":0},{"board":2,"state":0},{"board":3,"state":0}],"build_sequence":[18...` |
| K10_Neural_Variable | Neural-Variable-Research-Kit | Experiment-13 | PASS | 8 | Induced-variable runtime evaluation across six learned graph variants | `{"known_cases_passed":5,"known_cases":[{"graph":"pair","inputs":[132,132,32],"final_board":48},{"graph":"xor","inputs":[132,132,32],"final_board":32},{"graph...` |
| K11_Active_Neural | Active-Neural-Research-Kit | Experiment-12 | PASS | 8 | Active experiment selection, bounded audit model compilation and circuit runs | `{"known_atlas_bits":[0,1,1],"active_study_reason":"passed bounded audit","active_query_count":26,"active_model_compiled":true,"active_verified_words":[{"word...` |
| K12_Ownership_Neural | Ownership-Neural-Research-Kit | Experiment-14 | PASS | 5 | Ownership-language binding, operator analysis and owner inference | `{"claim_sentence":"Clara claims the red coin.","claim_item_index":1,"claim_inferred_owner":"Clara","owns_sentence":"Clara owns the red coin.","owns_item_inde...` |

## Performance upgrade (Python reference layer)

See `PERFORMANCE_REPORT.md` and `performance_report.json` for measured baseline vs specialized
and memoized evaluation of the exact 2-state Q31 affine law. The optimized evaluators were
checked bit-exact against the baseline on all 20 workload vectors. Timing values are host-local
measurements and are excluded from stable upgrade digests and from original build evidence.

## Honest scope and limitations

- The kits are bounded deterministic mathematical/neural-circuit experiments (Experiment 01-14 subset),
  not general intelligence, general English understanding, or proof of the research claims beyond
  each kit's stated finite experiments.
- This upgrade layer is Python + Node.js reference code. It does not create native C/C++/C#/ARM64/Linux/
  hardware/HSM/TPM/GPU/FPGA/wasm/TeX evidence; existing honest gate labels and 0-satisfied-card status
  of the original build are unchanged.
- The active-learning kit result is conditional on its candidate family and bounded audit, as stated
  by the kit itself; witnesses are included in the kit output.
- Original build files and `SHA256SUMS.txt` remain untouched; additions are covered by
  `SHA256SUMS_NEURAL_UPGRADE.txt`. PRODUCTION HOLD remains in force.

## Re-run

```sh
python apply_kits.py
```

or from this directory: `node apply_kits.js` (kit checks only).
