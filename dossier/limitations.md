# B03 — Limitations

## Probe target misses / environment blockers

- C# <-> C11 100,000 round-trips p50 < 10 us and zero GC allocations NOT executed (no C#/C11 toolchain); Python pipe reference only
- native PNRG1 workflow latency ~1.77 us NOT measured; Python replay only

## Global execution-environment limitations

- Reference implementation is Python 3.15.2 on Windows x64; there is no C11, C#, wasm, Verilog/Verilator, Rust, Go, Java, or TeX toolchain in this environment.
- No Linux host, ARM64 hardware, QEMU/KVM, TPM/HSM, FPGA, CUDA GPU, or OS-level sandbox is available; those gate portions are BLOCKED/PARTIAL/OPEN.
- Timing figures are single-host Python measurements and are excluded from the deterministic replay digest; they are indicative only and not native performance evidence.
- Probe workloads are scaled/synthetic fixtures; they do not replace real Helios repos, real financial ledgers, real 50 GB streams, real 72 h sensor logs, real 10M fuzz campaigns, HIL, or external audits.
- Witness-carrying R1CS/hash-commitment prototypes are explicitly NOT zero-knowledge and not succinct.
- Pure-Python Ed25519 verification is slow (~0.2 s per verify on this host); native latency targets (e.g. <10 ms) are therefore unmet in Python and recorded as target misses where probed.
- Paired cards are not individually adjudicated: 0 of {ncards} bound cards are claimed satisfied; keyword pre-screen is triage only. Finished Future archive verdicts are not evidence.
- Source locators inside vault cards were not dereferenced in this execution and are flagged PRIMARY_SOURCE_UNVERIFIED.

## Consequence

All builds remain under PRODUCTION HOLD. PASS labels are strictly local Python-reference scope; see `results.md` and `failure-cards.md` for the exact basis.
