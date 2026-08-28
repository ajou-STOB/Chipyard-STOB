# Custom23 Production Performance Evidence

Status: COMPLETE

## Frozen Gate 2/3 evidence

The evidence branch remains unmodified:

| Repository | Branch | Frozen SHA | Initial divergence |
| --- | --- | --- | --- |
| Chipyard | `step3/custom-reuse23-gate2` | `440913d8ab9204652fb0c4ecc4aa8d30038da3a5` | `0 0` |
| Gemmini | `step3/custom-reuse23-gate2` | `1d6efc37cbf5ff1018fd37e5b3295c672e5b6a16` | `0 0` |
| gemmini-rocc-tests | `step3/custom-reuse23-gate2` | `609fc038a070cb69d00b26949c36ba9686e0fe9c` | `0 0` |
| libgemmini | `step3/custom-reuse23-gate2` | `aad4766fbe662adc24b27f37de3a45f0175ca0c0` | `0 0` |

## Production fork points

All production branches are named `step3/custom-reuse23-perf`.

| Repository | Common-bench fork SHA |
| --- | --- |
| Chipyard | `e6a4a9448b5c62823e7a1ecbf90fe5ac43e3c754` |
| Gemmini | `5ed95d7a55432705bc7ec173aae6ff2de73aa3c1` |
| gemmini-rocc-tests | `f8083fffc1677db62a7b4e2bdb1c1cd5c5f712bc` |
| libgemmini | `2b0f1cf61f9ffaa6fe3efdb58e56c31954b93d36` |

## Production-only port

Included:

- libgemmini funct23 functional no-op decode
- funct23 software constant and configuration wrapper
- J-major paired-I Rolling-SW and Custom23 submissions
- real Custom23 B pointers and neutral software B slot
- compiler memory clobber on `gemmini_fence()`
- separate, diagnostics-disabled performance and strong targets
- post-window tiling capture and existing production RDMA/WDMA counters

Excluded:

- focused T0-T7 source and output
- reuse policy event counters
- Gate 2 policy/slot trace prints
- diagnostic counter definitions and diagnostic targets

## libgemmini red-green evidence

Same Custom23 strong ELF:

- common model: `tohost = 1337`, exit `57`
- production no-op decode: correctness PASS, exit `0`
- installed production library SHA256:
  `271e858eac01990f975e9945d1930b1070b389d03a0a18ae6568ec1710fa9785`

## Software build and Spike

All six production targets built as static RISC-V ELF64 executables.

Final run-artifact SHA256:

| Target | SHA256 |
| --- | --- |
| baseline perf | `96fd43eb4737b9969f5b21bc0788e8c0b4d869c58d78acd5fadac9cbb2595783` |
| Rolling-SW perf | `fa19959083e4df930f7f5188b3b84d923652df9f08483874f3da60b356156a46` |
| Custom23 perf | `8edf4c7df9e731f42cabe4634741c51867ef74dc979e979deb60843d5838ef12` |
| baseline strong | `3c638bb11c8ba984e6223a2a4be1b8d0c653196bf5f54af3e4b96e1d1f3fb9af` |
| Rolling-SW strong | `f30977dcd24429bfa220db65ce91311d7afa45990180cc263f2cc781b59b789d` |
| Custom23 strong | `e454ce98d021904eb79e3b81e4ef810cb05d89fa91656bef5e49bb9ae454326f` |

The auto-tiler returns its actual `tile_I/J/K` as one packed scalar. The caller
decodes and checks `tile_I/J/K` and `I0/J0/K0` only after `b2`. Objdump shows
two identical scalar pack instructions before `b1`, no stack spill through
`b2`, and all checks/prints after `b2`. The six former capture globals were
removed; final ELFs have zero `gemmini_last_*` symbols.

Funct23 decode:

| Target | Count | Example word |
| --- | ---: | --- |
| baseline perf | 0 | - |
| Rolling-SW perf | 0 | - |
| Custom23 perf | 1 | `0x2ef2b07b` |
| baseline strong | 0 | - |
| Rolling-SW strong | 0 | - |
| Custom23 strong | 1 | `0x2efd307b` |

Fresh Spike strong results:

| Policy | Correctness | Tiling |
| --- | --- | --- |
| Baseline | PASS | `5 x 6 x 16`, `2/3/1` |
| Rolling-SW | PASS | `5 x 6 x 16`, `2/3/1` |
| Custom23 | PASS | `5 x 6 x 16`, `2/3/1` |

Spike cycle and dummy counter values are not performance evidence.

Final clean-source strong Verilator results:

| Policy | E2E cycles / instret | generic RDMA / WDMA bytes | Correctness | Log SHA256 |
| --- | ---: | ---: | --- | --- |
| Baseline | `37764 / 783` | `557056 / 32768` | PASS | `57f7b3428b54cfd219e6779979f3717173cb4961cdad2b6b5178d7c8d5f85712` |
| Rolling-SW | `37480 / 838` | `360448 / 32768` | PASS | `2a5d132fbd06f1915eb001c5b7d2c8cd35d41eabf39c237d1b05c768f1f123db` |
| Custom23 | `37524 / 843` | `360448 / 32768` | PASS | `07677a0e36a722ab2415da6ff55681281ab01617780ca4d23ed111d1ece733b1` |

All three report actual tiling `5 x 6 x 16`, `I0/J0/K0 = 2/3/1`,
empty stamps `2/2` cycles and `2/2` instret, and correctness PASS. Strong
target cycles are correctness evidence only and are excluded from the final
performance comparison.

## Simulator identities

### Simulator A - canonical common-bench

```text
Chipyard source SHA: e6a4a9448b5c62823e7a1ecbf90fe5ac43e3c754
Gemmini source SHA:  5ed95d7a55432705bc7ec173aae6ff2de73aa3c1
CONFIG:               GemminiRocketConfig
Build:                make -C sims/verilator clean CONFIG=GemminiRocketConfig
                      make -C sims/verilator CONFIG=GemminiRocketConfig -j6
Preserved path:       /tmp/reuse23-production/simulator-baseline-e6a4a944-5ed95d7a
SHA256:               a2b91a2cba92f75f57ca319e27738810aed50bfb93dcd993eccce2e15ddc7aac
Size:                 13294680
mtime:                2026-08-28 08:39:38.760726547 +0900
Generated RTL:        /tmp/reuse23-production/generated-baseline-e6a4a944-5ed95d7a
Build-log SHA256:     86c360c9b2a77b24c2c7cdcc2438ed46461f1d3a88b7f0ec07ff36a8cd20e01a
```

### Simulator B - Custom23 production

```text
Chipyard branch:       step3/custom-reuse23-perf
Gemmini branch:        step3/custom-reuse23-perf
Gemmini fork SHA:      5ed95d7a55432705bc7ec173aae6ff2de73aa3c1
CONFIG:                GemminiRocketConfig
Build:                 make -C sims/verilator clean CONFIG=GemminiRocketConfig
                       make -C sims/verilator CONFIG=GemminiRocketConfig -j6
Preserved path:        /tmp/reuse23-production/simulator-custom23-production
SHA256:                c883106bcb04280af6b90105260546198f6fbfd1994b8e37ef009a67d84d14dc
Size:                  13270368
mtime:                 2026-08-28 08:45:05.576205472 +0900
Generated RTL:         /tmp/reuse23-production/generated-custom23-production
Build-log SHA256:      9bfaceed995e2f2657c3c28913c5e769da04e64dc80e3ba13c2d93652ff6736c
GemminiISA.scala:      e16ab07d95c8425f57440b57c5e88f147415055312c36a94449d45aef1142c38
LoopMatmul.scala:      c73bd3e9e4131dfdc4ce094380928099bf84de2608d65344983d22614cfe3af9
Generated LoopMatmul:  5c87603ccacdd7cc7b76aaba862fb890dc404128196cf32022b30cec264f2e6f
```

Generated production RTL audit:

- funct23 decode occurrence: 1
- `REUSE23_TRACE`: 0
- `REUSE23_EVENT`: 0
- reuse diagnostic counter tokens: 0

## Disabled non-interference

The exact same final baseline ELF was run on both independently built
simulators.

| Metric | Canonical simulator | Custom23 simulator |
| --- | ---: | ---: |
| API-complete cycles | 37581 | 37581 |
| API-complete instret | 770 | 770 |
| outer-fence cycles | 3 | 3 |
| outer-fence instret | 3 | 3 |
| E2E cycles | 37584 | 37584 |
| E2E instret | 773 | 773 |
| generic RDMA bytes | 557056 | 557056 |
| generic WDMA bytes | 32768 | 32768 |
| correctness | PASS | PASS |
| actual tile / I0/J0/K0 | `5 x 6 x 16` / `2/3/1` | `5 x 6 x 16` / `2/3/1` |

Baseline ELF objdump funct23 count is zero. Therefore no funct23 command or
policy activation occurs in either run.

Raw logs:

| Run | Path | SHA256 |
| --- | --- | --- |
| canonical + baseline | `/tmp/reuse23-production/final3-canonical-baseline.log` | `4b59cb54f07e4b19b61cbb2f780ecb6ad85b5cee28ad3ea87eaf5bca0214012c` |
| Custom23 + baseline | `/tmp/reuse23-production/final3-custom-baseline-r1.log` | `3b202f799771af7357ef7dab30326f9677a0250aeb278f07e8d45ca2e9d9a80e` |

Disabled non-interference verdict: PASS. Correctness, cycles, instret, tiling,
and generic memory traffic are exactly equal.

## Traffic metric semantics

The production target intentionally exposes only the generic Gemmini RDMA and
WDMA counters. These count all accelerator DMA traffic and are not a
per-operand useful-byte counter.

For the observed `I0/J0/K0 = 2/3/1`, the software-level useful B traffic is
computed from the actual tiles:

```text
sum(tile_J) = 96 + 96 + 64 = 256
one complete B traversal = 256 * 256 * sizeof(elem_t) = 65536 bytes
Baseline B useful bytes = I0 * 65536 = 131072
Rolling/Custom23 B useful bytes = one paired-I traversal * 65536 = 65536
```

The generic RDMA totals are reported separately and are not converted into B
useful bytes.

Production scheduling proof:

- `gemmini.h` maps `outer` to `j0 = outer / I0`,
  `i0 = outer % I0` for both reuse policies: J-major paired-I order.
- Rolling-SW submits a null B pointer for the second I consumer.
- Custom23 submits the same real B descriptor to both normal `LOOP_WS`
  commands; the production RTL validates that descriptor.
- `LoopMatmul.scala` selects B scratchpad slot 1 or 2 from `reusePairIndex(0)`.
- The first consumer records the descriptor; the second matching consumer
  receives `b_dram_addr = 0`, suppressing only its B load.
- No Stage-B paired-loop command, DMA datapath, scratchpad port, RS entry, or
  RocketCore dependency was added. Both consumers remain ordinary queued
  `LOOP_WS` commands.

The frozen Gate 2/3 branch supplies the diagnostic slot/skip trace; this
production branch preserves the functional source logic and removes those
trace/event/assertion hooks.

## Repeated production performance

All performance runs use Simulator B with no runtime multiplier or diagnostic
option:

```text
/tmp/reuse23-production/simulator-custom23-production <final-ELF>
```

Raw repeated results:

| Policy | Rep | API cycles / instret | Fence cycles / instret | E2E cycles / instret | RDMA / WDMA bytes | Log SHA256 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Baseline | 1 | `37581 / 770` | `3 / 3` | `37584 / 773` | `557056 / 32768` | `3b202f799771af7357ef7dab30326f9677a0250aeb278f07e8d45ca2e9d9a80e` |
| Baseline | 2 | `37581 / 770` | `3 / 3` | `37584 / 773` | `557056 / 32768` | `e048c4c111b9efc0e41d0b8fa0378567d05bc8416317f9f77b582851d415f502` |
| Baseline | 3 | `37581 / 770` | `3 / 3` | `37584 / 773` | `557056 / 32768` | `365b5d022c694d9f54fbe0390746d1341a5f26a16425a9fd59a5ab70f63b87ea` |
| Rolling-SW | 1 | `37278 / 823` | `20 / 3` | `37298 / 826` | `360448 / 32768` | `f88e0d53876d11a12eb87de707537cc5541daf8a0370f25aeaaf286e5cd6e710` |
| Rolling-SW | 2 | `37278 / 823` | `20 / 3` | `37298 / 826` | `360448 / 32768` | `521047199d2787af9edd62ef428de6958d6534fc03afb2b0b4001fa1210898b0` |
| Rolling-SW | 3 | `37278 / 823` | `20 / 3` | `37298 / 826` | `360448 / 32768` | `61f402ccd7cf8836a84399ae1b90ea140376e1b33488eacd9c587d54e29ca35a` |
| Custom23 | 1 | `37315 / 820` | `3 / 3` | `37318 / 823` | `360448 / 32768` | `3d285f8d2c2c8c31695e4691ffd7703d0db225d7c52319a943567d627a6dbea6` |
| Custom23 | 2 | `37315 / 820` | `3 / 3` | `37318 / 823` | `360448 / 32768` | `b5d0da1014193a39ee2c9668424700a6992815f9dba2a7f6ddaf2f84efc981dd` |
| Custom23 | 3 | `37315 / 820` | `3 / 3` | `37318 / 823` | `360448 / 32768` | `2ecadd381541b655c09a6e82b7cad4ed94b3ce444b426c9b3b2ded273ab20702` |

Raw log paths are
`/tmp/reuse23-production/final3-custom-baseline-r{1,2,3}.log`,
`/tmp/reuse23-production/final3-rolling-r{1,2,3}.log`, and
`/tmp/reuse23-production/final3-custom23-r{1,2,3}.log`.

All nine runs report:

- actual tile `5 x 6 x 16`, `I0/J0/K0 = 2/3/1`
- empty stamps `2/2` cycles and `2/2` instret
- correctness PASS
- generic WDMA 32768 bytes

Each policy's three repetitions are field-for-field identical. Therefore
minimum, median, and maximum are equal and no variance explanation is needed.

Final deterministic comparison:

| Policy | API cycles / instret | Fence cycles / instret | E2E cycles / instret | B useful bytes | Generic RDMA bytes |
| --- | ---: | ---: | ---: | ---: | ---: |
| Baseline | `37581 / 770` | `3 / 3` | `37584 / 773` | 131072 | 557056 |
| Rolling-SW | `37278 / 823` | `20 / 3` | `37298 / 826` | 65536 | 360448 |
| Custom23 | `37315 / 820` | `3 / 3` | `37318 / 823` | 65536 | 360448 |

Cycle comparison against Baseline:

| Policy | API reduction | API speedup | E2E reduction | E2E speedup |
| --- | ---: | ---: | ---: | ---: |
| Rolling-SW | 303 cycles / 0.806258% | 1.008128x | 286 cycles / 0.760962% | 1.007668x |
| Custom23 | 266 cycles / 0.707804% | 1.007129x | 266 cycles / 0.707748% | 1.007128x |

Custom23 is 37 API cycles and 20 E2E cycles slower than Rolling-SW:
0.099254% and 0.053622%, respectively. Its E2E speedup relative to
Rolling-SW is 0.999464x.

Both reuse policies reduce generic RDMA by 196608 bytes / 35.294118% and B
useful traffic by 65536 bytes / 50%. Generic RDMA and B useful bytes are
distinct metrics as described above.

## Final performance verdict

Production performance evidence gate: PASS. Custom23 is correct, deterministic,
disabled-non-interfering, and faster than Baseline in both API and E2E cycles.
It does not outperform Rolling-SW on this workload.

## Delivery pins

```text
libgemmini 69e56b712e1ada1e4bc7e4ab3854ab1e95fbe741
rocc-tests  19e48ec297a4a61f12b561fa82dc010abaeec430
Gemmini     433c4479752d5c7f58662e6de892330af5f1a3e0
Chipyard    containing commit on step3/custom-reuse23-perf
```
