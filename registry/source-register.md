# B03 — Source Register (RG1)

Total sources: 31 (1 spec, 1 atlas, 1 config, 1 qualification probe, 27 paired vault locations, 1 locator policy).

| ID | Classification | Type | Reference | Verification |
|---|---|---|---|---|
| SRC-SPEC-B03 | source-stated | institutional_master_prompt | attachment_extracted/01_Modular_Master_Prompts_001_041/03_Helios_CartWheel_Crystallize_Melt_Sidecar_ | file hash verified against work/specs.json manifest |
| SRC-ATLAS-B03 | source-stated | portfolio_index | attachment_extracted/00_Atlas_and_Index/00_Master_Portfolio_Index_Dependency_Matrix_UMF_8S_001_041.m | verified in v2.0 package manifest |
| SRC-CONFIG-B03 | implementation-choice | versioned_configuration | config.json | hashed in artifacts_digest.json and preflight/report.json |
| SRC-PROBE-B03 | computed-evidence | qualification_probe | qualification/b03_core.json | executed by src/run_*.py and reproduced in 3 cold replay subprocesses (timing-stripped digest) |
| SRC-FF-D00319 | vault-context (archive-reported) | finished_future_programme | D00319 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00159 | vault-context (archive-reported) | finished_future_programme | D00159 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00479 | vault-context (archive-reported) | finished_future_programme | D00479 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00399 | vault-context (archive-reported) | finished_future_programme | D00399 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-PV-P01359 | vault-context | prompt_workflow_vault_location | P01359 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-FF-D00019 | vault-context (archive-reported) | finished_future_programme | D00019 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00099 | vault-context (archive-reported) | finished_future_programme | D00099 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00139 | vault-context (archive-reported) | finished_future_programme | D00139 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00039 | vault-context (archive-reported) | finished_future_programme | D00039 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00179 | vault-context (archive-reported) | finished_future_programme | D00179 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00239 | vault-context (archive-reported) | finished_future_programme | D00239 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00259 | vault-context (archive-reported) | finished_future_programme | D00259 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00359 | vault-context (archive-reported) | finished_future_programme | D00359 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-PV-P07101 | vault-context | prompt_workflow_vault_location | P07101 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P06333 | vault-context | prompt_workflow_vault_location | P06333 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P07080 | vault-context | prompt_workflow_vault_location | P07080 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P01360 | vault-context | prompt_workflow_vault_location | P01360 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P07650 | vault-context | prompt_workflow_vault_location | P07650 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P01955 | vault-context | prompt_workflow_vault_location | P01955 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P05014 | vault-context | prompt_workflow_vault_location | P05014 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P03482 | vault-context | prompt_workflow_vault_location | P03482 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P01954 | vault-context | prompt_workflow_vault_location | P01954 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P00265 | vault-context | prompt_workflow_vault_location | P00265 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P05384 | vault-context | prompt_workflow_vault_location | P05384 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P02291 | vault-context | prompt_workflow_vault_location | P02291 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P07093 | vault-context | prompt_workflow_vault_location | P07093 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P00835 | vault-context | prompt_workflow_vault_location | P00835 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |

## Locator policy

- Primary-source locators inside vault cards (external URLs/files) are flagged **PRIMARY_SOURCE_UNVERIFIED**; they were not dereferenced in this execution.
- Finished Future archive verdicts are treated as archive-reported context only and are **not** used as build evidence.
- Paired cards are bound by phase in the v2.0 package `phase_crosswalk.csv`; **0 cards are claimed individually satisfied** in this pass.
- v2.0 package counts: {"anchors": 81, "cards": 1927, "cards_finished_future": 144, "cards_prompt_vault": 1783, "context": 907, "core": 692, "distinct_locators": 24, "locations": 27, "locations_finished_future": 12, "locations_prompt_vault": 15, "phases": 6, "spine": 247}
