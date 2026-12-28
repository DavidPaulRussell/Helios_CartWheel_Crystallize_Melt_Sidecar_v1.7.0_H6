# B03 — Task Evidence & Card Traceability (RG4)

**Portfolio cards bound to B03:** 1927 total (1783 Prompt Vault + 144 Finished Future) from 27 paired locations (15 PV + 12 FF).
**Anchors:** 81 · **Spine:** 247 · **Core:** 692 · **Context:** 907.

## Phase execution evidence

| Phase | Gate result | Evidence files | Key observed metrics |
|---:|---|---|---|
| 0 | PARTIAL | validation/phase_0.json, validation/phase_0_report.md, qualification/b03_core.json | probe ok=True; target_misses=2 |
| 1 | PASS | validation/phase_1.json, validation/phase_1_report.md, qualification/b03_core.json | probe ok=True; target_misses=2 |
| 2 | PARTIAL | validation/phase_2.json, validation/phase_2_report.md, qualification/b03_core.json | probe ok=True; target_misses=2 |
| 3 | PASS | validation/phase_3.json, validation/phase_3_report.md, qualification/b03_core.json | probe ok=True; target_misses=2 |
| 4 | PARTIAL | validation/phase_4.json, validation/phase_4_report.md, qualification/b03_core.json | probe ok=True; target_misses=2 |
| 5 | OPEN | validation/phase_5.json, validation/phase_5_report.md, qualification/b03_core.json | probe ok=True; target_misses=2 |

## Card compliance status (honest accounting)

- **0 of 1927 bound cards are claimed individually satisfied in this pass.** Execution validates B03 pipeline mechanics on synthetic fixtures, not the domain-specific acceptance checks of paired cards.
- **All 81 anchors** are listed below with phase/stage/RG binding. Keyword pre-screen only: 66 have a generic-control keyword hit and 15 do not. **Pre-screen is a triage aid, not evidence.** All 81 anchors remain OPEN — not individually adjudicated.
- **Spine rows (247)**: Prompt-Vault universal SHEP controls repeated across locations plus Finished Future lifecycle controls. Their intent is reflected at RG-gate level; individual card compliance remains OPEN.
- **Core/Context cards (1599)** remain registered in v2.0 `registry/cards.csv`; not individually adjudicated.
- **External locators** inside cards (URLs/raw paths) were not dereferenced: `PRIMARY_SOURCE_UNVERIFIED`.

Keyword pre-screen summary by phase (triage aid only):

| Phase | Anchors | Generic-control keyword hit (not compliance) | No keyword hit |
|---:|---:|---:|---:|
| 0 | 15 | 12 | 3 |
| 1 | 11 | 10 | 1 |
| 2 | 20 | 17 | 3 |
| 3 | 5 | 5 | 0 |
| 4 | 14 | 10 | 4 |
| 5 | 16 | 12 | 4 |

### Anchor disposition appendix (all OPEN - not individually adjudicated)

| Card | Src | Programme/Location | Title | Phase | Stage / RG | Status | Pre-screen signal |
|---|---|---|---|---:|---|---|---|
| `SHEP:04263/C026` | PV | P07101 Neuro-symbolic instruction verification | Automatic scorer | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04263/C034` | PV | P07101 Neuro-symbolic instruction verification | Significance test plan | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04263/C039` | PV | P07101 Neuro-symbolic instruction verification | Failure classification | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04254/C028` | PV | P07080 Neural code generation | Static analysis adapter | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04254/C038` | PV | P07080 Neural code generation | Branch isolation manager | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04254/C078` | PV | P07080 Neural code generation | Merge readiness gate | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:01126/C023` | PV | P01955 Continual Learning Bench | Agent interface adapter | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:01126/C026` | PV | P01955 Continual Learning Bench | Automatic scorer | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:01126/C039` | PV | P01955 Continual Learning Bench | Failure classification | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:02804/C031` | PV | P05014 Internal continual learning | Supervised objective branch | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:02804/C033` | PV | P05014 Internal continual learning | Distillation objective branch | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:02804/C056` | PV | P05014 Internal continual learning | Catastrophic-forgetting test | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:01886/C024` | PV | P03482 External lifelong learning | Memory consolidation module | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:01886/C025` | PV | P03482 External lifelong learning | Memory conflict resolver | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:01886/C058` | PV | P03482 External lifelong learning | Forgetting-policy ablation | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:01125/C029` | PV | P01954 Continual learning | Context extension interface | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:01125/C043` | PV | P01954 Continual learning | Activation memory estimate | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:01125/C075` | PV | P01954 Continual learning | Weight drift analysis | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00116/C024` | PV | P00265 Agent memory evolution | Memory consolidation module | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00116/C025` | PV | P00265 Agent memory evolution | Memory conflict resolver | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00116/C058` | PV | P00265 Agent memory evolution | Forgetting-policy ablation | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:03060/C031` | PV | P05384 Language-model knowledge distillation | Supervised objective branch | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:03060/C032` | PV | P05384 Language-model knowledge distillation | Preference objective branch | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:03060/C056` | PV | P05384 Language-model knowledge distillation | Catastrophic-forgetting test | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `TOPIC:T26-C073-S01` | PV | P01359 Catastrophic forgetting of opponents | Confirm the exact meaning | 0 | S1_SCOPE / RG0 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T26-C073-S04` | PV | P01359 Catastrophic forgetting of opponents | Carry out the topic-specific work | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T26-C073-S08` | PV | P01359 Catastrophic forgetting of opponents | Investigate candidate causes | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `TOPIC:T11-C068-S01` | PV | P01360 Catastrophic policy forgetting | Confirm the exact meaning | 0 | S1_SCOPE / RG0 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T11-C068-S07` | PV | P01360 Catastrophic policy forgetting | Instrument the first divergence | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T11-C068-S08` | PV | P01360 Catastrophic policy forgetting | Investigate candidate causes | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `TOPIC:T39-C054-S04` | PV | P02291 Dark experience replay | Carry out the topic-specific work | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T39-C054-S08` | PV | P02291 Dark experience replay | Collect paired or independent evidence | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T39-C054-S15` | PV | P02291 Dark experience replay | Package the evidence | 5 | S10_HANDOFF / RG8 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T26-C051-S04` | PV | P07093 Neural Replicator Dynamics | Carry out the topic-specific work | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `TOPIC:T26-C051-S11` | PV | P07093 Neural Replicator Dynamics | Challenge the result | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `TOPIC:T26-C051-S15` | PV | P07093 Neural Replicator Dynamics | Package the evidence | 5 | S10_HANDOFF / RG8 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `COMP:P0004-01` | PV | P06333 Meta-Continual Learning of Neural Fields | Modular architecture | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `COMP:P0004-02` | PV | P06333 Meta-Continual Learning of Neural Fields | Optimization-based meta-learning | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'test' (NOT compliance evidence) |
| `COMP:P0004-03` | PV | P06333 Meta-Continual Learning of Neural Fields | Fisher-information-maximizing loss for NeRF | 2 | S6_BUILD / RG4 | OPEN | no keyword hit |
| `COMP:P0384-01` | PV | P07650 Optimal Protocols for Continual Learning via Statistical Physics and Control Theory | Statistical-physics training equations | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `COMP:P0384-02` | PV | P07650 Optimal Protocols for Continual Learning via Statistical Physics and Control Theory | Optimal control | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `COMP:P0384-04` | PV | P07650 Optimal Protocols for Continual Learning via Statistical Physics and Control Theory | Forgetting dynamics | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `PORT:C0070.062.T01` | PV | P00835 Automated Markdown generation | Specify the contract | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `PORT:C0070.062.T04` | PV | P00835 Automated Markdown generation | Connect the component to its consumer | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `PORT:C0070.062.T08` | PV | P00835 Automated Markdown generation | Validate limits, portability, or operational quality | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00319/C004` | FF | D00319 Forgetting-safe personalisation in scientific agent workflows — AI-Build-AI x Accelerating life sciences research | Rung 2: serving runtime and kernels | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'test' (NOT compliance evidence) |
| `D00319/C006` | FF | D00319 Forgetting-safe personalisation in scientific agent workflows — AI-Build-AI x Accelerating life sciences research | Inter-rung artifact registry and versioning | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00319/C007` | FF | D00319 Forgetting-safe personalisation in scientific agent workflows — AI-Build-AI x Accelerating life sciences research | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00159/C004` | FF | D00159 Forgetting-safe personalisation in agent security controls — Agent-skill supply-chain attacks x Action-safety scoring | Rung 2: serving runtime and kernels | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'test' (NOT compliance evidence) |
| `D00159/C005` | FF | D00159 Forgetting-safe personalisation in agent security controls — Agent-skill supply-chain attacks x Action-safety scoring | Rung 3: evaluation and feedback loop | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `D00159/C007` | FF | D00159 Forgetting-safe personalisation in agent security controls — Agent-skill supply-chain attacks x Action-safety scoring | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00479/C004` | FF | D00479 Forgetting-safe personalisation in image generation pipelines — AdaCache x AutoStudio | Rung 2: serving runtime and kernels | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'test' (NOT compliance evidence) |
| `D00479/C005` | FF | D00479 Forgetting-safe personalisation in image generation pipelines — AdaCache x AutoStudio | Rung 3: evaluation and feedback loop | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `D00479/C007` | FF | D00479 Forgetting-safe personalisation in image generation pipelines — AdaCache x AutoStudio | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00399/C005` | FF | D00399 Forgetting-safe personalisation in training and serving frameworks — AI-Infra-Auto-Driven-SKILLS x academy | Measurement apparatus: latency, throughput, energy | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'bound' (NOT compliance evidence) |
| `D00399/C008` | FF | D00399 Forgetting-safe personalisation in training and serving frameworks — AI-Infra-Auto-Driven-SKILLS x academy | Break-even and crossover analysis | 5 | S9_HARDEN / RG7 | OPEN | no keyword hit |
| `D00399/C010` | FF | D00399 Forgetting-safe personalisation in training and serving frameworks — AI-Infra-Auto-Driven-SKILLS x academy | Portability across hardware and stack | 4 | S8_VERIFY / RG6 | OPEN | no keyword hit |
| `D00019/C002` | FF | D00019 Forgetting-safe personalisation in agent runtimes — Agent Development Kit x Agent Cards | Contender specification: Agent Development Kit, Agent Cards, and ablations | 0 | S2_SOURCE / RG1 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00019/C005` | FF | D00019 Forgetting-safe personalisation in agent runtimes — Agent Development Kit x Agent Cards | Scoring function and judge validation | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `D00019/C008` | FF | D00019 Forgetting-safe personalisation in agent runtimes — Agent Development Kit x Agent Cards | Cost accounting and equal-budget enforcement | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'audit' (NOT compliance evidence) |
| `D00099/C007` | FF | D00099 Forgetting-safe personalisation in serving runtimes — Agent-Assisted SGLang Development x 1.58-bit FLUX | Ownership, RACI and cadence | 2 | S6_BUILD / RG4 | OPEN | no keyword hit |
| `D00099/C008` | FF | D00099 Forgetting-safe personalisation in serving runtimes — Agent-Assisted SGLang Development x 1.58-bit FLUX | Evidence pipeline and artifact promotion | 5 | S9_HARDEN / RG7 | OPEN | no keyword hit |
| `D00099/C010` | FF | D00099 Forgetting-safe personalisation in serving runtimes — Agent-Assisted SGLang Development x 1.58-bit FLUX | Programme risk and contingency | 4 | S8_VERIFY / RG6 | OPEN | no keyword hit |
| `D00139/C005` | FF | D00139 Forgetting-safe personalisation in code-agent toolchains — Agent2Agent protocol (A2A) x API-Bank | Instrumented arena and isolation | 0 | S4_PREP / RG3 | OPEN | no keyword hit |
| `D00139/C010` | FF | D00139 Forgetting-safe personalisation in code-agent toolchains — Agent2Agent protocol (A2A) x API-Bank | Bypass discovery and disclosure log | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `D00139/C012` | FF | D00139 Forgetting-safe personalisation in code-agent toolchains — Agent2Agent protocol (A2A) x API-Bank | Residual risk register and sign-off | 5 | S10_HANDOFF / RG8 | OPEN | keyword pre-screen hit: 'monitor' (NOT compliance evidence) |
| `D00039/C002` | FF | D00039 Forgetting-safe personalisation in retrieval and memory systems — Activation Beacon x BGE M3-Embedding | Method anatomy: invariants versus incidentals | 0 | S2_SOURCE / RG1 | OPEN | keyword pre-screen hit: 'invariant' (NOT compliance evidence) |
| `D00039/C005` | FF | D00039 Forgetting-safe personalisation in retrieval and memory systems — Activation Beacon x BGE M3-Embedding | Distribution shift characterisation | 0 | S4_PREP / RG3 | OPEN | no keyword hit |
| `D00039/C008` | FF | D00039 Forgetting-safe personalisation in retrieval and memory systems — Activation Beacon x BGE M3-Embedding | Confound and leakage audit | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `D00179/C002` | FF | D00179 Forgetting-safe personalisation in language-model architectures — ABQ-LLM x Agent-Attention | Contender specification: ABQ-LLM, Agent-Attention, and ablations | 0 | S2_SOURCE / RG1 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00179/C005` | FF | D00179 Forgetting-safe personalisation in language-model architectures — ABQ-LLM x Agent-Attention | Scoring function and judge validation | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `D00179/C008` | FF | D00179 Forgetting-safe personalisation in language-model architectures — ABQ-LLM x Agent-Attention | Cost accounting and equal-budget enforcement | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'audit' (NOT compliance evidence) |
| `D00239/C005` | FF | D00239 Forgetting-safe personalisation in video generation systems — Agentic video keyframe search x AdaJEPA | Measurement apparatus: latency, throughput, energy | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'bound' (NOT compliance evidence) |
| `D00239/C008` | FF | D00239 Forgetting-safe personalisation in video generation systems — Agentic video keyframe search x AdaJEPA | Break-even and crossover analysis | 5 | S9_HARDEN / RG7 | OPEN | no keyword hit |
| `D00239/C010` | FF | D00239 Forgetting-safe personalisation in video generation systems — Agentic video keyframe search x AdaJEPA | Portability across hardware and stack | 4 | S8_VERIFY / RG6 | OPEN | no keyword hit |
| `D00259/C007` | FF | D00259 Forgetting-safe personalisation in embodied robot policies — Agent World Model x Active perception | Ownership, RACI and cadence | 2 | S6_BUILD / RG4 | OPEN | no keyword hit |
| `D00259/C008` | FF | D00259 Forgetting-safe personalisation in embodied robot policies — Agent World Model x Active perception | Evidence pipeline and artifact promotion | 5 | S9_HARDEN / RG7 | OPEN | no keyword hit |
| `D00259/C010` | FF | D00259 Forgetting-safe personalisation in embodied robot policies — Agent World Model x Active perception | Programme risk and contingency | 4 | S8_VERIFY / RG6 | OPEN | no keyword hit |
| `D00359/C002` | FF | D00359 Forgetting-safe personalisation in trading strategy programs — Candidate failure rate x Baseline prompt comparison | Method anatomy: invariants versus incidentals | 0 | S2_SOURCE / RG1 | OPEN | keyword pre-screen hit: 'invariant' (NOT compliance evidence) |
| `D00359/C005` | FF | D00359 Forgetting-safe personalisation in trading strategy programs — Candidate failure rate x Baseline prompt comparison | Distribution shift characterisation | 0 | S4_PREP / RG3 | OPEN | no keyword hit |
| `D00359/C008` | FF | D00359 Forgetting-safe personalisation in trading strategy programs — Candidate failure rate x Baseline prompt comparison | Confound and leakage audit | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
