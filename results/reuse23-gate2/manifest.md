# funct23 Reuse Scheduling Gate Evidence

Status: COMPLETE - FUNCTIONAL RTL GATE 2 and SCHEDULING GATE 3 passed.

This manifest records functional and scheduling evidence only. Cycle counts are
sanity values. It makes no speedup, PPA, area, or Fmax claim.

## Execution environment

- Date: 2026-08-28 KST
- Host: `kim-Victus-by-HP-15L-Gaming-Desktop-TG02-0xxx`
- OS: `Linux 6.8.0-111-generic x86_64 GNU/Linux`
- CPU: `12th Gen Intel(R) Core(TM) i5-12400F`, 12 logical CPUs
- Branch: `step3/custom-reuse23-gate2`

## Canonical starting revisions

| Repository | Starting SHA |
| --- | --- |
| Chipyard | `750a299f6798058aae2f5d453a9b641e0fa0c56b` |
| Gemmini | `6d5579076b7367b7fb1a8ad496dc539033863c1f` |
| gemmini-rocc-tests | `afb2878192f0e5bfe95991ade08d8cb7de0549da` |
| libgemmini | `aad4766fbe662adc24b27f37de3a45f0175ca0c0` |

All four repositories started on the requested branch with upstream divergence
`0 0`. Allowed top-level untracked paths were `.omo/` and
`Miniforge3-Linux-x86_64.sh`.

## Build commands

Scala compile:

```sh
source ./env.sh
sbt 'gemmini/compile'
sbt 'chipyard/compile'
```

Focused bare-metal artifacts:

```sh
source ./env.sh
TOP=$(realpath generators/gemmini/software/gemmini-rocc-tests)
BUILD="$TOP/build/bareMetalC"
make -C "$BUILD" -f "$TOP/bareMetalC/Makefile" \
  abs_top_srcdir="$TOP" src_dir="$TOP/bareMetalC" XLEN=64 \
  PREFIX=examples-bareMetalC BAREMETAL_ONLY=1 -j4 \
  tiled_matmul_ws_perf_baseline_strong-baremetal \
  tiled_matmul_ws_perf_rolling_strong-baremetal \
  tiled_matmul_ws_perf_custom23_strong-baremetal \
  tiled_matmul_ws_perf_baseline_reuse_diag-baremetal \
  tiled_matmul_ws_perf_rolling_reuse_diag-baremetal \
  tiled_matmul_ws_perf_custom23_reuse_diag-baremetal \
  tiled_matmul_ws_perf_custom23_policy_diag-baremetal \
  tiled_matmul_ws_perf_custom23_overlap_diag-baremetal \
  reuse_sched23_test-baremetal \
  reuse_sched23_test_spike-baremetal
```

Fresh Verilator simulator:

```sh
cd sims/verilator
source ../../env.sh
make CONFIG=GemminiRocketConfig -j6
```

Spike invocation form:

```sh
spike --extension=gemmini <bare-metal-elf>
```

Verilator invocation form:

```sh
sims/verilator/simulator-chipyard.harness-GemminiRocketConfig \
  <bare-metal-elf>
```

## Installed libgemmini

- Source SHA: `aad4766fbe662adc24b27f37de3a45f0175ca0c0`
- Installed path: `$RISCV/lib/libgemmini.so`
- Installed SHA256:
  `271e858eac01990f975e9945d1930b1070b389d03a0a18ae6568ec1710fa9785`

## Fresh simulator identity

- Path: `sims/verilator/simulator-chipyard.harness-GemminiRocketConfig`
- Build mtime: `2026-08-28 01:36:45.571660224 +0900`
- Size: `13280400` bytes
- SHA256:
  `722c404cc599a5b925b3e8c4bc18a25b8c22059341b3e6ae9a8842f20a89121f`
- Freshness: PASS; simulator mtime is newer than modified RTL.

## Mixed counter snapshot correction

The first symmetric diagnostic run exposed an observability defect:
useful-byte traffic was correct, but mixed external/internal snapshot entries
reported `accepted=0` and unrelated LOAD2 values. `CounterFile` classified
every snapshot entry with the read-port-selected counter's external flag.

The fix passes each physical counter's own external/internal flag to snapshot
value selection. It does not change the funct23 datapath, DMA, scratchpad,
Reservation Station, or policy state.

- Red evidence: Custom23 `B=65536 B` but `accepted=0`; LOAD2 relationships
  invalid.
- `gemmini/compile`: PASS
- `chipyard/compile`: PASS
- Fresh simulator rebuild: PASS
- Green traffic diagnostics: PASS for baseline, Rolling-SW, and Custom23
- Corrected snapshot values:
  baseline LOAD2 `160`, Rolling-SW LOAD2 `80`, Custom23 LOAD2 `80`,
  Custom23 accepted `1`

## ELF identities

| Artifact | SHA256 |
| --- | --- |
| baseline strong | `e5c4551b1251e0c8a8e64761453e8787dfbd4184cbb70d6ebca4983a14a685d4` |
| Rolling-SW strong | `75d82e0e391712ea9eb2cf707a383e969f379775ead4a55b543ae772c566b29b` |
| Custom23 strong | `8afb6f2707ab63a2405d9db60f2c5ac517d67448f5e41420cce2618ce60a104c` |
| baseline traffic diagnostic | `61904dc724a44c7d3a70fd78a0637135ba068464943e6374a3626f01fc26bac7` |
| Rolling-SW traffic diagnostic | `8c7ffbcbd84a013db7303d60161096d1a548d6c71603f25982c809163b55dce2` |
| Custom23 traffic diagnostic | `32f56b64a4220ad2f491261e5b25a0c86ede0ccce3476ff9ccce8cd06dd70a77` |
| Custom23 policy diagnostic | `bc799b64c864e8b05efc1ae55126131402a73c6f3d6b388b43b031785f1a76bc` |
| Custom23 overlap diagnostic | `79b65490f2b050ad00297b23ff70fda69c57c89a6d8370366226d21a8a46025a` |
| focused RTL T0-T7 | `3f5b4bf97f22dc4091f45e54f88b1fef803991aa430a72df1121d21f36f47258` |
| focused Spike subset | `c7122cff608b0bfc7cffed589ad0d5a120f6eb98efbf5e2896d9b6103aa39660` |

## Static instruction evidence

| Policy ELF | funct23 count | Encoding |
| --- | ---: | --- |
| baseline strong | 0 | N/A |
| Rolling-SW strong | 0 | N/A |
| Custom23 strong | 1 | `0x2ee3307b` |

For `0x2ee3307b`, `(word >> 25) & 0x7f == 23`, opcode is
`custom-3`, and `rd == x0`.

## Spike functional results

| Workload | Result | Exit |
| --- | --- | ---: |
| baseline strong | Correctness PASS | 0 |
| Rolling-SW strong | Correctness PASS | 0 |
| Custom23 strong | Correctness PASS | 0 |
| focused functional subset T0-T7 | 8/8 PASS | 0 |

Spike timing is not interpreted as performance evidence.

## Strong RTL correctness

Canonical workload: `I=128`, `J=256`, `K=256`, nonzero A/B/D and
full software-gold output comparison.

All repetitions below completed on the final snapshot-fix simulator SHA.

| Policy | Repetition 1 E2E cycles / instret | Repetition 2 E2E cycles / instret | Correctness | Exit |
| --- | --- | --- | --- | ---: |
| baseline | `37755 / 780` | `37755 / 780` | PASS / PASS | 0 / 0 |
| Rolling-SW | `37612 / 845` | `37612 / 845` | PASS / PASS | 0 / 0 |
| Custom23 | `37509 / 843` | `37509 / 843` | PASS / PASS | 0 / 0 |

Repetition identity: PASS. These cycle values are sanity evidence only.

Final-simulator Baseline repetition identity: PASS (`37755 / 780` twice).
Final-simulator Rolling-SW repetition identity: PASS (`37612 / 845` twice).
Final-simulator Custom23 repetition identity: PASS (`37509 / 843` twice).

## Focused RTL T0-T7

The full suite passed again on simulator SHA
`722c404cc599a5b925b3e8c4bc18a25b8c22059341b3e6ae9a8842f20a89121f`.

| Test | Purpose | Result |
| --- | --- | --- |
| T0 | disabled non-interference | PASS |
| T1 | pair_count=1 lifecycle | PASS |
| T2 | pair_count=3 scheduling | PASS |
| T3 | back-to-back state isolation | PASS |
| T4 | explicit clear and canonical fallback | PASS |
| T5 | descriptor-mismatch fallback | PASS |
| T6 | malformed positive config rejection | PASS |
| T7 | accepted FLUSH clear | PASS |

Observed counters:

| Test | received | accepted | rejected | first | second | auto-clear | fallback/clear event | final active |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| T0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| T1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 0 |
| T2 | 1 | 1 | 0 | 3 | 3 | 1 | 0 | 0 |
| T3 | 2 | 2 | 0 | 2 | 2 | 2 | 0 | 0 |
| T4 | 2 | 1 | 0 | 1 | 0 | 0 | explicit clear 1 | 0 |
| T5 | 1 | 1 | 0 | 1 | 0 | 0 | descriptor mismatch 1 | 0 |
| T6 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| T7 | 1 | 1 | 0 | 1 | 0 | 0 | flush clear 1 | 0 |

## Main-workload policy events

Final `custom23-policy-diag` result:

- correctness PASS, exit 0
- received 1, accepted 1, rejected 0
- first 3, second 3
- descriptor mismatch 0, unsupported 0
- auto-clear 1
- final active 0, observed by the symmetric traffic diagnostic

## Ordered slot and skip trace

Final main-workload `REUSE23_TRACE`:

```text
pair=0 phase=first  slot=1 skipB=0
pair=0 phase=second slot=1 skipB=1
pair=1 phase=first  slot=2 skipB=0
pair=1 phase=second slot=2 skipB=1
pair=2 phase=first  slot=1 skipB=0
pair=2 phase=second slot=1 skipB=1
```

- slot sequence: `1,1,2,2,1,1` - PASS
- skipB sequence: `0,1,0,1,0,1` - PASS
- each pair keeps one slot, and consecutive pairs alternate slots - PASS
- filtered `+verbose` recapture correctness: PASS
- filtered `+verbose` recapture exit: 0

## Operand useful-byte traffic

All three symmetric diagnostics passed correctness and exited 0.

| Operand | Baseline observed | Rolling-SW observed | Custom23 observed |
| --- | ---: | ---: | ---: |
| A read | 32768 B | 32768 B | 32768 B |
| B read | 131072 B | 65536 B | 65536 B |
| D read | 8192 B | 8192 B | 8192 B |
| Other read | 0 B | 0 B | 0 B |
| WDMA | 32768 B | 32768 B | 32768 B |

Custom23 B traffic equals Rolling-SW and is exactly half baseline.

## LOAD2 relationships

| Policy | LOAD2 allocated |
| --- | ---: |
| Baseline | 160 |
| Rolling-SW | 80 |
| Custom23 | 80 |

- Custom23 equals Rolling-SW: PASS.
- Custom23 equals baseline divided by two: PASS.
- Custom23 second consumers assert `skipB=1`; aggregate LOAD2 has no count
  beyond the three Rolling-SW-equivalent first-consumer loads: PASS.

## Overlap and no-overwrite sanity

Final simulator result:

- correctness: PASS, exit 0
- load-only: 983 cycles
- store-only: 332 cycles
- execute-only: 24288 cycles
- load-store: 0 cycles
- load-execute: 7140 cycles
- store-execute: 3228 cycles
- load-store-execute: 782 cycles
- execute active: 33284 cycles
- no same-slot-overwrite or Reservation Station assertion output
- no middle fence in the paired diagnostic path

Nonzero load-execute and load-store-execute intervals prove current compute
overlaps next B loading while the alternate-slot invariants remain active.

## Gate verdict

- FUNCTIONAL RTL GATE 2: PASS
- SCHEDULING GATE 3: PASS
- READY FOR PERFORMANCE GATE: YES

No performance comparison or PPA work has been started.

## Final validation note

All repository diff checks and all listed bare-metal target builds passed.
Repeated links of an unchanged target produce different whole-ELF SHA256
values because non-loadable ELF metadata is nondeterministic in this toolchain;
`objdump -d` and `objdump -s` hashes remained identical across forced rebuilds.
The ELF identities above are the exact artifacts used for the recorded runs.

## Delivered revisions

| Repository | Delivered SHA |
| --- | --- |
| gemmini-rocc-tests | `609fc038a070cb69d00b26949c36ba9686e0fe9c` |
| Gemmini | `1d6efc37cbf5ff1018fd37e5b3295c672e5b6a16` |
| libgemmini | `aad4766fbe662adc24b27f37de3a45f0175ca0c0` |
| Chipyard | this manifest's containing commit; recorded in the final report |
