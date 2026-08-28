# Custom23 Production PPA Evidence

Status: COMPLETE

## Flow selection

Highest available comparable flow:

```text
Yosys 0.67+135 (ac5910309-dirty)
ABC 1.01
Sky130 HD TT, 25 C, 1.8 V
```

Liberty:

```text
.conda-env/share/pdk/sky130A/libs.ref/sky130_fd_sc_hd/lib/
sky130_fd_sc_hd__tt_025C_1v80.lib
SHA256 8e78e14442062dba34d414fca6490b2f6b96038d4510d1438ca44fee31487135
428 parsed cells
```

Unavailable:

- working Hammer CLI (`hammer-shell` missing)
- OpenROAD or OpenSTA
- commercial synthesis/place-and-route tools
- SRAM Liberty/LEF/GDS macros

Therefore this work reports an identically constrained, technology-mapped
Sky130 synthesis proxy. It does not claim placed/routed ASIC area, signoff
Fmax, SRAM area/timing, power, routability, or congestion.

## Comparison contract

Both variants use the same:

- top and hierarchy
- same emitted module set and identical synthesis command, apart from
  variant-specific input/output paths
- Yosys/ABC versions
- Sky130 Liberty
- 50 ns ABC mapping target
- `sky130_fd_sc_hd__buf_1` ABC combinational-network input driver
- 33.5 fF ABC combinational-network output load
- flattening and optimization sequence
- memory treatment

Constraint file:

```text
results/reuse23-ppa/sky130-abc.constr
SHA256 fedfc73a3c18115a9c0a5091534eb21381b801fa6a193d992eb1cb8c7be937e7
```

The changed control hierarchy is synthesized with:

```text
Top: LoopMatmul
Frontend: Yosys read_slang
Assertions/timing statements: ignored identically
Queue memory: same 2 x 274-bit register-array mapping
Synthesis: coarse synth, memory_map, techmap
FF legalization: DFF_P / DFF_PN0 / DFF_PN1
Mapping: dfflibmap plus ABC -D 50000
ABC network I/O: sky130_fd_sc_hd__buf_1 driver, 33.5 fF load
```

The default Yosys Verilog frontend could not parse the generated assignment
patterns. The installed Slang frontend parsed each variant's generated source
without source rewriting.

## Baseline reports

Original path:

```text
/tmp/reuse23-production/ppa-loop-baseline
```

Primary stat JSON SHA256:

```text
b7f9ee36c59b5f02ca1efa59c0682ca45ddfa9c0c703422f5f8ac84770562de7
```

## Custom23 reports

Original path:

```text
/tmp/reuse23-production/ppa-loop-custom23
```

Primary stat JSON SHA256:

```text
24075c72b83a58dbd814b9eb0613f8dcdb777c7be8e452bd46def79899ce7a12
```

## PPA comparison

LoopMatmul technology-mapped synthesis proxy:

| Metric | Baseline | Custom23 | Delta | Delta % |
| --- | ---: | ---: | ---: | ---: |
| Liberty cell-area sum | 243120.6720 | 275132.6240 | +32011.9520 | +13.1671% |
| combinational area | 202041.2736 | 229368.7328 | +27327.4592 | +13.5257% |
| sequential area | 41079.3984 | 45763.8912 | +4684.4928 | +11.4035% |
| FF count | 2052 | 2286 | +234 | +11.4035% |
| cell count | 33355 | 38056 | +4701 | +14.0938% |
| ABC delay proxy | 15220.15 ps | 15436.02 ps | +215.87 ps | +1.4183% |
| Fmax proxy | 65.7024 MHz | 64.7835 MHz | -0.9188 MHz | -1.3985% |
| arithmetic headroom vs 50 ns target | 34.77985 ns | 34.56398 ns | -0.21587 ns | - |

ABC mapped combinational summary:

```text
Baseline: Gates=31305 Area=202050.03 Delay=15220.15 ps
Custom23: Gates=35772 Area=229377.48 Delay=15436.02 ps
```

Pre-synthesis LoopMatmul `$mul` cells:

```text
Baseline: 14
Custom23: 16
```

Custom23 adds two runtime multiplication expressions, `max_i * max_k` and
`max_j * max_k`, in the capacity predicate. They are included in the RTL
passed through the common mapping flow. No dedicated source-level multiplier
optimization was applied; the aggregate area and delay deltas cannot be
attributed to those expressions alone.

## Whole-Gemmini logic-only comparison

The first whole-Gemmini exploratory run entered default ABC but reached its
one-hour limit before producing any final report, so it contributes no
metrics. The installed Yosys does not support an `abc -fast` option; that
syntax probe stopped before ABC and also contributes no metrics.

A supported reduced ABC script was first validated on LoopMatmul, then run
without a timeout for both whole-Gemmini variants sequentially:

```text
strash
&get -n
&nf 50000
&put
buffer
upsize 50000
dnsize 50000
stime -p
```

Comparison checks:

- normalized Yosys commands are identical except input/output roots
- normalized generated filelists are identical: 592 entries each
- both use the same Sky130 Liberty and ABC network I/O constraint
- both keep 214 memories / 2,639,115 bits unmapped
- both have 214 `$memrd_v2` and 214 `$memwr_v2` cells
- both final `check` reports contain zero problems

Whole-Gemmini technology-mapped logic-only synthesis proxy:

| Metric | Baseline | Custom23 | Delta | Delta % |
| --- | ---: | ---: | ---: | ---: |
| Liberty cell-area sum | 8055673.529681 | 8089338.316881 | +33664.787200 | +0.417902% |
| combinational cell area | 6621297.849682 | 6650278.144082 | +28980.294400 | +0.437683% |
| sequential cell area | 1434375.679999 | 1439060.172799 | +4684.492800 | +0.326588% |
| FF count | 71650 | 71884 | +234 | +0.326588% |
| mapped Sky130 cell count | 1057261 | 1061794 | +4533 | +0.428749% |
| ABC delay proxy | 32556.04 ps | 32556.04 ps | 0.00 ps | 0.000000% |
| Fmax proxy | 30.7163 MHz | 30.7163 MHz | 0.0000 MHz | 0.000000% |
| arithmetic headroom vs 50 ns target | 17.44396 ns | 17.44396 ns | 0.00000 ns | - |

Raw reports:

| Variant | Original path | JSON SHA256 | Yosys-log SHA256 |
| --- | --- | --- | --- |
| Baseline | `/tmp/reuse23-production/ppa-gemmini-fast-baseline-v2` | `3eedc5f0601423df9f1773181f2642e87072928db3fdc6fe1d83183499e5d730` | `05460d3b606ccf90ffc3e39e31146dada97afec3859d96e0f80f8c45b80cbc8e` |
| Custom23 | `/tmp/reuse23-production/ppa-gemmini-fast-custom23-v2` | `68d172c9e092537706a22388c9a0e990f75879f257ca6d4787888067483eb069` | `48ccb7498aa736616ca43ba21b8f2849466f43182593ae505942e382ffb4b1cb` |

Each `yosys.log` first line records the exact raw invocation. Normalizing only
the variant-specific generated-source and report roots makes those invocations
identical.

The whole-Gemmini area values are Liberty cell-area sums, not physical core
area. The unmapped memories contribute no SRAM macro area or timing. There is
no wire-load, placement, clock-tree, routing, or signoff analysis. The reduced
ABC script is a paired sensitivity flow; the optimized LoopMatmul comparison
above is retained as the changed-hierarchy view.

## Frequency-adjusted timing

Primary whole-Gemmini proxy:

| Policy | E2E cycles | Fmax proxy | Execution time proxy | Speedup vs Baseline |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 37584 | 30.7163 MHz | 1223.586207 us | 1.000000x |
| Rolling-SW | 37298 | 30.7163 MHz | 1214.275180 us | 1.007668x |
| Custom23 | 37318 | 30.7163 MHz | 1214.926301 us | 1.007128x |

The whole-Gemmini critical-delay/Fmax proxy is unchanged, so the Custom23
execution-time reduction is the same 0.707748% as its E2E cycle reduction.
Its ratio-form speedup is 1.007128x. Custom23 remains 0.053622% slower than
Rolling-SW.

Changed-hierarchy sensitivity using the optimized LoopMatmul Fmax proxies:

| Policy | E2E cycles | Local Fmax proxy | Local time sensitivity | Speedup vs Baseline |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 37584 | 65.7024 MHz | 572.033898 us | 1.000000x |
| Rolling-SW | 37298 | 65.7024 MHz | 567.680937 us | 1.007668x |
| Custom23 | 37318 | 64.7835 MHz | 576.041739 us | 0.993042x |

This local-hierarchy calculation is a sensitivity bound, not a whole-chip
clock result. It shows that if LoopMatmul became the system critical path, its
1.3985% local Fmax penalty would outweigh the measured cycle reduction.

## Final PPA verdict

PPA evidence gate: PASS. The paired reports are complete and comparable.
Custom23 adds logic area and FFs; no whole-Gemmini critical-delay/Fmax-proxy
change is observed in this flow.

## Delivery pins

```text
libgemmini 69e56b712e1ada1e4bc7e4ab3854ab1e95fbe741
rocc-tests  19e48ec297a4a61f12b561fa82dc010abaeec430
Gemmini     433c4479752d5c7f58662e6de892330af5f1a3e0
Chipyard    containing commit on step3/custom-reuse23-perf
```
