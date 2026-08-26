# STOB Step 3: `XGEMMINI.REUSE_SCHED` Design

Status: **DESIGN READY FOR IMPLEMENTATION**. Source provenance restores
`tile_I=5,tile_J=6,tile_K=16`, therefore `I0=2,J0=3,K0=1` for the measured
128x256x256 Rolling-SW workload. Gate 8A and 8B both pass.

## A. Purpose

The fixed resident-B experiment reduced B traffic but made E2E worse
(39,473 cycles). It created a WAR dependency and lost producer lookahead.
Rolling-SW succeeds because it keeps one B slab alive for two consumers,
alternates B slots 1 and 2, omits the second consumer's B `LOAD2`, and leaves
the existing reservation-station lookahead schedule intact.

`XGEMMINI.REUSE_SCHED` is therefore a scheduling-policy command, not a new
prefetch engine. It describes a two-consumer B reuse lifetime to LoopMatmul.
Existing LOAD/execute commands and ReservationStation dependency handling remain
the execution mechanism.

Current prototype measurements:

| case | E2E | instret | useful B read | mesh utilization |
|---|---:|---:|---:|---:|
| Canonical | 37,962 | 772 | 131,072 bytes | 85.95% |
| Rolling-SW | 37,627 | 824 | 65,536 bytes | 87.14% |
| fixed resident-B | 39,473 | -- | -- | -- |

## B. ISA encoding

* major opcode: existing `XCUSTOM_ACC`
* funct: `23`
* name: `XGEMMINI.REUSE_SCHED`
* `rs1[7:0]`: `pair_count`
* `rs1[8]`: `strict_check`
* `rs1[63:9]`: reserved, must be zero
* `rs2`: must be zero
* `rd`: unused; instruction returns no architectural result

`pair_count=0` is an explicit policy clear. v1 has no repeat or auto-clear bit.
Policy automatically clears after the last accepted pair. Completion means the
command was accepted by LoopMatmul's local policy consumer; it does not mean
either LOOP_WS or its memory operations completed.

The command has no memory side effect and is not a fence. Software must issue
the required ordering and final existing Gemmini fence. Existing funct values
and commands retain their behavior; a core without funct-23 support must reject
the instruction as illegal rather than reinterpret it.

## C. Software contract

Software issues `XGEMMINI.REUSE_SCHED` after all five LOOP_WS config commands
needed for the first loop and before the first LOOP_WS. It then submits
J-major paired-I loops:

```text
(i0,j0), (i1,j0), (i0,j1), (i1,j1), ...
```

For v1:

* `outer I0 == 2`, `outer K0 == 1`;
* each pair consumes the same B slab;
* software passes the real B pointer in both LOOP_WS address configurations;
* software selects B slot 1 for the first pair, slot 2 for the next pair,
  alternating thereafter;
* software passes the real B pointer on first consumers and relies on hardware
  to replace the second consumer's B load base with zero;
* A/B transpose, resadd, and unsupported shapes use canonical software;
* software guarantees capacity-safe tiles and correct J-major paired-I order;
* software does not issue another policy command while a policy sequence or
  either LOOP_WS context is active.

Hardware owns pair parity, second-consumer identification, descriptor matching,
slot selection, B-load suppression, mismatch abort, and final auto-clear.
Hardware does not infer software outer-loop I0/J0/K0 concepts from a single
LOOP_WS descriptor.

Unsupported shape or failed policy acceptance falls back to canonical behavior.
The wrapper must make fallback observable only through performance counters or
debug status; correctness must not depend on the policy being accepted.

## D. LoopMatmul local consume

Current routing is `Controller.raw_cmd_q -> LoopConv -> LoopMatmul -> Controller`
and then ReservationStation. Controller queues every funct without filtering.
LoopConv has no funct-23 case and forwards it. LoopMatmul currently recognizes
only funct 8 and 9--13 as loop commands, so an unknown funct is forwarded and
would reach ReservationStation, whose assertion rejects it.

Production pseudocode:

```scala
val isReuseConfigCmd = cmd.bits.cmd.inst.funct === LOOP_WS_CONFIG_REUSE
val policyIdle       = !reuseActive && !loop_configured && contextsEmpty
val reuseFire        = cmd.valid && isReuseConfigCmd && policyIdle

val isLocalCmd = isReuseConfigCmd

io.out.bits := Mux(loop_configured, generatedCmd, cmd.bits)
io.out.valid := Mux(loop_configured, generatedValid,
  cmd.valid && !is_loop_config_cmd && !is_loop_run_cmd && !isLocalCmd)

cmd.ready := Mux(isLocalCmd,
  policyIdle && io.out.ready,
  Mux(is_loop_cmd, !loop_being_configured.configured,
      !loop_configured && io.out.ready))

when (reuseFire) {
  // Decode rs1, validate reserved bits and rs2, then latch policy.
}
```

The exact implementation must give the local command a `cmd.ready` path that
does not depend on ReservationStation readiness. `reuseFire` is the only
policy-command state transition. The command is absent from `io.out.valid`,
therefore cannot allocate an RS entry. It completes at LoopMatmul and does not
hold `io.busy` after consumption.

## E. State and descriptors

Final v1 state:

| state | meaning |
|---|---|
| `reuseActive` | policy owns the next eligible LOOP_WS sequence |
| `reusePairCount` | remaining paired-I pairs |
| `reusePairIndex` | current pair number; parity selects slot |
| `reuseSecondConsumer` | next matching LOOP_WS is second consumer |
| `reuseStrictCheck` | mismatch abort policy when set |
| `reuseFault` | sticky diagnostic/fallback state until clear/flush/reset |

The policy snapshots this descriptor for the first consumer:

* B DRAM address;
* B stride;
* `max_j`, `max_k`;
* `pad_j`, `pad_k`;
* B transpose.

`max_i` and `pad_i` are deliberately not compared. v1 software fixes I0 to two
and pairs consumers by sequence; I dimensions do not determine B slab identity.
The hardware still rejects a LOOP_WS outside the v1 shape contract before
enabling reuse. A future general policy must add I fields.

Two context safety condition:

```text
contextsEmpty = !loops(0).configured && !loops(1).configured &&
                !loops(0).running && !loops(1).running
```

This must be implemented from the actual registered context fields, not from
`loop_configured` alone. Current source defines two contexts, head/tail IDs,
and `loop_being_configured`; it does not provide one named `contextsEmpty`
signal.

### Gate 6 source conclusion

**PASS for materialized policy state.** `LOOP_WS_CONFIG_*` fields are written
to `loop_being_configured` before the LOOP_WS fire
(`LoopMatmul.scala:900-948`). On the LOOP_WS fire, the selected context's
`configured` bit is set. Subsequent request issue reads the selected
registered context (`LoopMatmul.scala:967-1081`), not the incoming command.
The head context remains stable while its stage-start flags are active; after
all five completion flags, `head_loop.reset()` runs and `head_loop_id`
toggles (`LoopMatmul.scala:1104-1106`). The tail context is selected for a
second configuration only while head is configured.

Therefore Custom23 metadata must be copied into each context at LOOP_WS
accept. No execution-stage lookup of mutable global reuse state is allowed.
With that materialization rule, two contexts preserve independent policy
fields. Existing shared `is_resadd` remains outside this proof and v1 must
reject resadd.

## F. Consumer transitions

First consumer:

1. require supported v1 shape and `reuseActive`;
2. choose B slot `1 + (reusePairIndex & 1)`;
3. require configured `b_ex_spad_id` to equal selected slot;
4. snapshot B descriptor;
5. retain real B DRAM address;
6. allow existing `LOAD2`.

Second consumer:

1. require same descriptor and next paired-I position;
2. require same selected B slot;
3. set the loop context's B DRAM address to zero;
4. let existing `LoopMatmulLdB` zero-address path suppress B loading;
5. keep `b_ex_spad_id` unchanged for execute address generation.

Pair completion increments `reusePairIndex`, clears
`reuseSecondConsumer`, and selects the alternate slot for the next pair.
After the last second consumer, clear `reuseActive`, count, index, and
descriptor-valid state.

## B-local address capacity proof

The measured software revision uses generated parameters
`DIM=16`, `BANK_NUM=4`, `BANK_ROWS=4,096`, `ACC_ROWS=1,024`
(`software/gemmini-rocc-tests/include/gemmini_params.h:7-19`). These values
drive software tiling. RTL `GemminiConfigs.defaultConfig` declares
`sp_capacity=256 KB`, `acc_capacity=64 KB` (`GemminiConfigs.scala:37-42`).
The active hardware configuration must keep generated software parameters
consistent in production. Conservative generated partition is 8,192 rows;
declared 256 KB RTL capacity gives 131,072 rows per context partition. Both
are capacity-safe for measured tile.

The source auto-tiler computes:

```text
db_max_tile_i_j = floor(sqrt((ACC_ROWS/2)/DIM)) = floor(sqrt(32)) = 5
db_max_tile_k   = (BANK_NUM*BANK_ROWS/4/DIM)/5 = 256/5 = 51
initial tile    = 5, 5, 16
```

Its fill loop increases J to 6 (`5*6*16 = 480 <= ACC_ROWS/2`) but rejects
I=6 (`6*6*16 = 576 > ACC_ROWS/2`). K is already the complete K dimension.
Final tile is therefore `tile_I=5,tile_J=6,tile_K=16`.

For 128x256x256 and `DIM=16`:

```text
total blocks = I=8, J=16, K=16
I0 = ceil(8/5)  = 2
J0 = ceil(16/6) = 3
K0 = ceil(16/16)= 1
```

For a non-tail B slab, one B footprint is:

```text
B rows = tile_K * tile_J * DIM = 16 * 6 * 16 = 1,536 rows
B bytes = 1,536 * DIM * 1 byte = 24,576 bytes
```

`b_ex_spad_id` maps in both load and execute paths
(`LoopMatmul.scala:967-1008`). With one partition of 8,192 rows:

| B slot | `addr_end` | B interval, half-open |
|---:|---:|---|
| 1 | `8,192` | `[6,656, 8,192)` |
| 2 | `16,384` | `[14,848, 16,384)` |

A non-tail A slab uses `tile_I*tile_K*DIM = 5*16*16 = 1,280` rows:

| A slot | `addr_start` | A interval for 64x256 A slab |
|---:|---:|---|
| 1 | `0` | `[0, 1,280)` |
| 2 | `8,192` | `[8,192, 9,472)` |

Thus A and B intervals do not overlap, including when both IDs have same
parity. D/C live in accumulator addresses, not scratchpad addresses.
Different B slots are disjoint by `8,192` rows. If active RTL capacity is
256 KB, intervals expand to slot 1 `[129,536,131,072)`, slot 2
`[260,608,262,144)`, A slot 1 `[0,1,280)`, and A slot 2
`[131,072,132,352)`; these are also isolated. Slot 2 ends at the physical
scratchpad limit and includes the two globally reserved top DIM rows
(`GBL_B_SP_ROW_ADDR_1/2`); these rows are the existing global B reservation,
not an additional live A/D region, and current LOOP_WS already uses this
mapping.

Tail B slab uses `tile_J=4`, so its actual footprint is 1,024 rows and fits
inside the same reserved interval. Tail A slab uses `tile_I=3`, so it is
smaller. Total live A+B rows per slot are at most `1,280+1,536=2,816`,
below `8,192`; no A/B or slot overlap exists.

**Gate 8A: PASS.** Exact generated-parameter intervals fit the conservative
8,192-row partition. The declared 256 KB RTL partition is larger and also
isolates A, B, D/C, and alternate B slot.

**Gate 8B: PASS.** Current canonical software auto-tiler produces
`I0=2,J0=3,K0=1`; paired-I B reuse is real, not an explicit tile override.

## Rolling-SW versus Custom23 command semantics

Under actual `I0=2,J0=3,K0=1`, table entries are:

| pair | consumer | B DRAM address | B slot | LOAD2 | PRELOAD source | COMPUTE source |
|---:|---|---|---:|---|---|---|
| 0 | first `(i0,j0)` | `B[j0=0]` | 1 | yes | slot 1 | slot 1 |
| 0 | second `(i1,j0)` | `0` / NULL | 1 | no | slot 1 | slot 1 |
| 1 | first `(i0,j1)` | `B[j0=1]` | 2 | yes | slot 2 | slot 2 |
| 1 | second `(i1,j1)` | `0` / NULL | 2 | no | slot 2 | slot 2 |
| 2 | first `(i0,j2)` | `B[j0=2]` | 1 | yes | slot 1 | slot 1 |
| 2 | second `(i1,j2)` | `0` / NULL | 1 | no | slot 1 | slot 1 |

Rolling-SW materializes NULL as B DRAM address zero before LOOP_WS
(`gemmini.h:780-856`). Custom23 keeps real B address in both software
commands, then materializes zero into the second consumer's context at
LOOP_WS accept. Both produce identical generated LOAD2 behavior, preload
source, compute source, and B traffic.

ReservationStation load dependencies use destination local-address overlap
(`ReservationStation.scala:295-307`). Pair N compute reads slot 1 or 2;
pair N+1 B load writes the alternate slot. Their intervals above are disjoint,
so pair N compute cannot recreate fixed resident-B WAR dependency. Within a
pair, second consumer has no B load, while both computes read same resident
slot. The normal A and C/D dependencies remain unchanged.

## G. Fallback

| condition | action |
|---|---|
| B address, stride, dimension, or padding mismatch | set `reuseFault`; execute current LOOP_WS canonically; clear active reuse |
| B transpose | reject reuse; canonical load |
| resadd | reject reuse; canonical load |
| `pair_count=0` | clear policy and fault; consume locally |
| sequence ends before second consumer | clear policy at explicit sequence end/flush; no B correctness change |
| FLUSH_CMD | clear policy state and pass existing flush command |
| new LOOP_WS config while active | reject policy for that context; canonical LOOP_WS |

Canonical fallback means current LOOP_WS remains in the normal LoopMatmul path
and `b_dram_addr` is nonzero, so `LoopMatmulLdB` emits its normal LOAD2.
`strict_check=1` may expose a fault for testing, but must not corrupt or
overwrite B. `strict_check=0` still aborts reuse and preserves correctness.

## H. Reset, flush, busy, fence

Reset initializes `reuseActive=false`, `reusePairCount=0`,
`reusePairIndex=0`, `reuseSecondConsumer=false`, `reuseStrictCheck=false`,
`reuseFault=false`, and invalidates the descriptor.

An explicit clear (`pair_count=0`) performs the same policy-state clear.
FLUSH_CMD clears policy state in the same accepted cycle before existing TLB
flush behavior continues. It must not clear unrelated loop or RS state beyond
existing flush semantics.

`reuseActive` must not be added to `io.busy`. A locally consumed policy command
does not represent work in the datapath; active policy state is metadata.
Existing `LoopMatmul.io.busy := cmd.valid || loop_configured` remains sufficient.
The final fence semantics do not change: fence still orders already-submitted
Gemmini work, and policy metadata is cleared before a new sequence can start.

## I. Assignment and ordering rules

* Build default LOOP_WS fields first, then apply reuse override to the selected
  loop context exactly once.
* Update policy state only on accepted local policy commands and LOOP_WS fire;
  config functs 9--13 never advance pair state.
* Give abort priority over pair advance. One cycle cannot both abort and
  advance.
* Never rewrite an already configured context. Policy selection happens before
  `loop_being_configured` is latched.
* Snapshot descriptor and selected slot before setting second-consumer
  `b_dram_addr=0`.
* Use registered context fields for both generated load and execute requests.
  Existing `b_ex_spad_id` mapping must remain identical on both paths.
* Do not use global `is_resadd` as policy state. Current source has a shared
  resadd register; v1 policy must be disabled for resadd, or implementation
  must prove that shared state cannot overlap policy-supported WS work.

## J. Implementation file plan

Production implementation would modify:

* `generators/gemmini/src/main/scala/gemmini/GemminiISA.scala`;
* `generators/gemmini/src/main/scala/gemmini/LoopMatmul.scala`;
* `generators/gemmini/include/gemmini.h` or its header generator source;
* `software/gemmini-rocc-tests/bareMetalC/tiled_matmul_ws_perf.c` or a
  separate focused test;
* Spike/libgemmini funct decode and model state.

Target files not modified:

* `Controller.scala`;
* `ReservationStation.scala`;
* `LoadController.scala`;
* `DMA.scala`;
* `Scratchpad.scala`;
* `RocketCore.scala`;
* mesh/systolic-array RTL.

Controller source audit shows no funct classification filter in active routing;
therefore no Controller change is planned. This assumption requires a focused
post-implementation compile/test review.

## K. Verification plan

No compile, rebuild, performance, or PPA work is part of this design task.
Implementation validation must include:

* custom-disabled non-interference;
* zero input;
* nonzero A/B/D;
* `pair_count=1`;
* `pair_count=3`;
* back-to-back sequences;
* explicit clear;
* reset and flush;
* descriptor mismatch fallback;
* transpose/resadd fallback;
* I/J tail cases.

Four-way performance comparison:

1. Canonical RTL + baseline software;
2. Custom23 RTL + baseline software;
3. Custom23 RTL + Rolling-SW;
4. Custom23 RTL + Custom23 software.

Minimum pass: correctness PASS, useful B read 65,536 bytes, E2E below 37,962
cycles.

Strong pass: E2E at most 37,627 cycles, `instret` below 824, useful B read
65,536 bytes, mesh utilization at least 87.14%.

PPA compares canonical production RTL against diagnostic-free Custom23
production RTL for area, register count, critical path, and Fmax.

## L. Stage B

Enter Stage B only if MVP is faster than canonical but slower than Rolling-SW,
or if `instret` reduction is insufficient. Stage B candidates:

* hardware/software paired-I LOOP_WS generation; or
* one command carrying both consumer descriptors.

Stage B is not part of v1 and must not expand v1's ISA contract prematurely.

## Rolling-SW provenance and tiling provenance

The 37,627-cycle Rolling-SW source is identified exactly:

* Chipyard `step3/prototype-rolling-b`: `174a8d5f896f1684a001fad432d32108af335178`
* Gemmini gitlink: `598fb2dc043a18b6ef314b2ce71464a157c21ee3`
* Gemmini source ancestry: `36b639cc0f37f7983d3a45a4c00eb4f6ee813624`
* rocc-tests gitlink: `b420f14d7a3c9579d5bbdae288d1d0ca4d737aa2`
* rolling source commit: `3b5ec438b81f37d66a4d10a075a09f45394dcd37`

`3b5ec43` adds rolling policy code to `tiled_matmul_ws_perf.c` and
`gemmini.h`; it does not add a tile override. Its generated parameters are
`DIM=16`, `BANK_NUM=4`, `BANK_ROWS=4096`, `ACC_ROWS=1024`
(`include/gemmini_params.h:7-19`). The measured source therefore computes
`tile_I=5,tile_J=6,tile_K=16`, `I0=2,J0=3,K0=1`.

| Branch/experiment | Chipyard SHA | Gemmini SHA | rocc-tests SHA | E2E | instret | tiling |
|---|---|---|---|---:|---:|---|
| `step3-base-1.13.0` | not present in origin | -- | -- | -- | -- | unavailable |
| `step3/common-bench` | `e6a4a9448b5c62823e7a1ecbf90fe5ac43e3c754` | `5ed95d7a55432705bc7ec173aae6ff2de73aa3c1` | `f8083fffc1677db62a7b4e2bdb1c1cd5c5f712bc` | baseline 37,962 | 772 | 5x6x16; 2x3x1 |
| `step3/reuse-policy` | `e6a4a9448b5c62823e7a1ecbf90fe5ac43e3c754` | `5ed95d7a55432705bc7ec173aae6ff2de73aa3c1` | `f8083fffc1677db62a7b4e2bdb1c1cd5c5f712bc` | not separately recorded | -- | 5x6x16; 2x3x1 |
| `step3/prototype-rolling-b` | `174a8d5f896f1684a001fad432d32108af335178` | `598fb2dc043a18b6ef314b2ce71464a157c21ee3` | `b420f14d7a3c9579d5bbdae288d1d0ca4d737aa2` | 37,627 Rolling-SW | 824 | 5x6x16; 2x3x1 |
| `step3/custom-reuse23-design` source | `174a8d5f896f1684a001fad432d32108af335178` | `598fb2dc043a18b6ef314b2ce71464a157c21ee3` | `b420f14d7a3c9579d5bbdae288d1d0ca4d737aa2` | not run | -- | 5x6x16; 2x3x1 |

The metric values are the previously recorded experiment results; repository
history contains source and commit provenance, not a committed measurement
log. The rolling and baseline rocc-tests parameter files have identical
capacity values. The `3b5ec43` diff changes reuse ordering and NULL B
arguments, not auto-tiler arithmetic. Gemmini `36b639c` adds diagnostics;
Chipyard `174a8d5f` only updates accumulator-config gitlink. No source or
commit evidence supports an 8x16x16 result for this workload.

Current canonical follows the same `tiled_matmul_auto` calculation and
generated parameters, but baseline policy keeps canonical i-major ordering:

```text
total blocks: I=8, J=16, K=16
tile: 5, 6, 16
I0=ceil(8/5)=2, J0=ceil(16/6)=3, K0=ceil(16/16)=1
```

Rolling policy changes only eligible ordering and B reuse:
`(0,0),(1,0),(0,1),(1,1),(0,2),(1,2)`, with B slots
`1,1,2,2,1,1`. It does not change tiling.

Root cause of earlier divergence classification: **H, measurement/source
provenance interpretation error**, not dimension, algorithm, capacity,
explicit override, macro, or Gemmini-version divergence. The earlier 8x16x16
calculation used ungenerated RTL defaults instead of
`software/gemmini-rocc-tests/include/gemmini_params.h`.

Explicit tile override is unnecessary for this recovered workload and has no
source evidence. A fair future protocol remains:
explicit-tile baseline vs explicit-tile Rolling-SW vs explicit-tile Custom23,
with identical dimensions, generated parameters, and tile values. Any baseline
versus explicit-Custom23 comparison mixes tiling and ISA effects and is invalid.
Baseline delta without a run is **IMPLEMENTATION/EXPERIMENT REQUIRED**.

## Source audit and design gate

### Source evidence

* `GemminiISA.scala:7-35`: active RTL funct assignments stop at 22; no 23.
* `Controller.scala:131-160`: raw RoCC commands queue, then pass through
  LoopConv and LoopMatmul.
* `Controller.scala:364-400`: active special handling covers flush, counter,
  clock gate, otherwise RS allocation.
* `LoopMatmul.scala:793-810`: two contexts, head/tail selection, current busy.
* `LoopMatmul.scala:851-862`: only LOOP_WS and 9--13 are locally recognized;
  other commands forward.
* `LoopMatmul.scala:900-948`: LOOP_WS config writes context fields.
* `LoopMatmul.scala:967-1008`: B slot selects both load `addr_end` and execute
  `b_addr_end`.
* `LoopMatmul.scala:178-216`: B loader emits LOAD2 and suppresses its request
  when base DRAM address is zero.
* `LoopMatmul.scala:1104-1115`: completed head context resets; module reset
  resets loop contexts.
* `ReservationStation.scala:295-307`: only load/store/execute classes are
  valid; unknown funct allocation asserts.
* `gemmini.cc:1549-1643`: functional model has no active funct-23 dispatch;
  unknown funct is illegal.
* `gemmini.h:157-194`: functional model constants have a commented legacy
  CISC overlap at 10--17, but no 23 collision.

### Twelve gate questions

1. **YES** - no active funct-23 definition or handler found across RTL,
   libgemmini, and headers; source evidence above.
2. **YES** - active Controller routing has no funct filter.
3. **YES** - LoopMatmul can locally consume it by adding local decode before
   ordinary forwarding.
4. **YES** - local command is removed from `io.out.valid`.
5. **YES** - policy metadata is excluded from `io.busy`.
6. **PASS** - policy is materialized into each LOOP_WS context at accept;
   head/tail lifecycle and registered request fields preserve both contexts.
   Resadd remains rejected because current `is_resadd` is shared.
7. **YES, conditionally** - zero base suppresses B loader; execute retains
   `b_ex_spad_id` mapping. Must verify generated context ordering.
8. **PASS** - Gate 8A address/capacity and Gate 8B workload applicability both
   pass for generated `5x6x16`, `I0=2,J0=3,K0=1`.
9. **YES, conditionally** - nonzero address remains canonical; mismatch path
   must avoid writing zero into the context.
10. **YES by proposed state machine** - reset, clear, flush, and last-pair
    transitions are explicit; implementation proof remains.
11. **YES** - software fixes paired-I shape/order; RTL checks descriptor and
    supported flags. Outer I/J/K concepts are not inferred from one descriptor.
12. **PASS** - source-level command table matches Rolling-SW: same B address
    sequence, slots, LOAD2 suppression, preload source, compute source, and
    disjoint alternating-slot dependencies. Runtime equivalence still needs
    implementation validation.

All twelve gate questions are resolved at source level. Runtime correctness,
performance, and PPA remain implementation validation work.

## Unresolved items

1. Prototype branch initially was absent locally and had to be fetched from
   origin; branch pointer creation succeeded locally.
2. `gemmini-rocc-tests` is nested under the Gemmini submodule, not a direct
   Chipyard submodule.
3. Pushes to all three origins failed because account `model3088` lacks write
   permission.
4. The recorded metric log is external to Git; source revision provenance is
   exact.
5. Runtime Custom23 equivalence and performance remain implementation tests.

**DESIGN READY FOR IMPLEMENTATION**
