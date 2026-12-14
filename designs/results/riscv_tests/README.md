# riscv-tests functional results

RTL-level functional simulation of the synthesized designs with the riscv-tests
p-suites (rv32ui, rv32um, rv32uc).

## Summary

| Core | converted (sv2v) | rv32ui | rv32um | rv32uc | Total |
|------|------------------|--------|--------|--------|-------|
| cv32e40p | yes | 43/43 | 8/8 | 1/1 | 52/52 |
| ibex | yes | 43/43 | 8/8 | 1/1 | 52/52 |
| miriscv | yes | 43/43 | 8/8 | n/a | 51/51 |
| scr1 | yes | 40/43 | 8/8 | 1/1 | 49/52 |
| picorv32 | no (control) | 42/43 | — | — | — |
| femtorv32 | no (control) | 41/43 | — | — | — |
| darkriscv | no (control) | 42/43 | 8/8 | 0/1 | — |
| serv | no | not simulated | | | |

- cv32e40p, ibex, miriscv pass all applicable tests of their ISA subsets.
- The three scr1 rv32ui failures (fence, fence_i, ma_data) are inherent
  architectural limitations of the original SCR1 core, not sv2v conversion
  artifacts.
- Control (native, unconverted) cores: picorv32 fails only `ma_data` (no unaligned
  data access); femtorv32 fails `auipc` (24-bit program counter) and `ma_data`;
  darkriscv fails the `ld_st` back-to-back load/store stress (rv32uc is not
  applicable, the compressed extension is not enabled in the run).
- serv could not be simulated: the repository contains only its top-level module.

Per-test results (tab: test, status) are in the accompanying `.tsv` files.
