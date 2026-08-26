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
* `rs1[63:8]`: reserved, must be zero
* `rs2`: must be zero
* `rd`: unused; instruction returns no architectural result

`pair_count=0` is an explicit policy clear. v1 has no repeat or auto-clear bit.
Policy automatically clears after the last accepted pair. Completion means the
command was accepted by LoopMatmul's local policy consumer; it does not mean
either LOOP_WS or its memory operations completed.

The command has no memory side effect and is not a fence. Existing Gemmini
encodings do not change. A Custom23 binary may run only on a Gemmini
configuration that implements funct 23. Current routing does not guarantee an
architectural illegal-instruction trap on unsupported hardware; a future
capability/version mechanism may make support discoverable.

## C. Software contract

Software checks the candidate conditions, then issues
`XGEMMINI.REUSE_SCHED` before the first LOOP_WS config sequence:

```text
REUSE_SCHED(J0)
CONFIG_BOUNDS
CONFIG_ADDRS_AB
CONFIG_ADDRS_DC
CONFIG_STRIDES_AB
CONFIG_STRIDES_DC
LOOP_WS
... next consumer CONFIG 9--13 ...
LOOP_WS
```

LOOP_WS submissions use J-major paired-I order:
`(i0,j0), (i1,j0), (i0,j1), (i1,j1), ...`.

| Software-only guarantee | RTL-checkable condition |
|---|---|
| WS evaluation mode | LOOP_WS command and no resadd |
| outer `I0 == 2`, outer `K0 == 1` | finite `pair_count`; descriptor sequence |
| J-major paired-I submission | first/second alternating LOOP_WS accepts |
| both consumers refer to one B slab | B address/stride/dimension/padding match |
| both consumers pass the real B pointer | nonzero first and second B address |
| no A/B transpose | transpose bits are zero |
| capacity-safe tile | selected slot address interval is in range |
| early exits issue `REUSE_SCHED(0)` | explicit-clear command is locally consumed |

Software retains the existing A slot mapping (`a_ex_spad_id` 1/2) and passes
neutral `b_ex_spad_id=0` on every LOOP_WS. Hardware owns pair parity, B slot
1/2 selection, context `b_ex_spad_id` override, second-consumer identification,
descriptor matching, B-load suppression, mismatch abort, and final auto-clear.
Config functs 9--13 remain legal while policy is active. A new positive
REUSE_SCHED is forbidden until the active policy ends; explicit clear remains
legal.

Custom23 software sequence:

```c
if (candidate_is_supported) {
  gemmini_reuse_sched(J0);
  for (j0 = 0; j0 < J0; j0++)
    for (i0 = 0; i0 < 2; i0++)
      submit_loop_ws(real_B_pointer(j0),
                     /* a_ex_spad_id = */ 1 + (i0 & 1),
                     /* b_ex_spad_id = */ 0);
  // Last second consumer auto-clears policy.
}
// Every early exit or error path after arming:
gemmini_reuse_sched(0);
```

## D. LoopMatmul local consume

Current routing is `Controller.raw_cmd_q -> LoopConv -> LoopMatmul -> Controller`
and then ReservationStation. Controller queues every funct without filtering.
LoopConv has no funct-23 case and forwards it. LoopMatmul currently recognizes
only funct 8 and 9--13 as loop commands, so an unknown funct is forwarded and
would reach ReservationStation, whose assertion rejects it.

Production pseudocode:

```scala
val isReuseConfigCmd = cmd.bits.cmd.inst.funct === LOOP_WS_CONFIG_REUSE
val pairCount        = cmd.bits.cmd.rs1(7, 0)
val encodingValid    = cmd.bits.cmd.rs1(63, 8) === 0.U &&
                       cmd.bits.cmd.rs2 === 0.U
val isExplicitClear  = pairCount === 0.U && encodingValid
val contextsEmpty    = loops.map(l => !l.configured && !l.running).reduce(_ && _)
val canStartPolicy   = !reuseActive && contextsEmpty &&
                       encodingValid && pairCount =/= 0.U
val incomingResadd   = is_loop_run_cmd && cmd.bits.cmd.rs2(2)
val resaddDrainRequired = reuseActive && incomingResadd && !contextsEmpty

val isLocalCmd = isReuseConfigCmd

io.out.bits := Mux(loop_configured, generatedCmd, cmd.bits)
io.out.valid := Mux(loop_configured, generatedValid,
  cmd.valid && !is_loop_config_cmd && !is_loop_run_cmd && !isLocalCmd)

cmd.ready := Mux(isLocalCmd,
  true.B,
  Mux(is_loop_cmd,
      !loop_being_configured.configured && !resaddDrainRequired,
      !loop_configured && io.out.ready))

val reuseCmdFire = cmd.valid && cmd.ready && isReuseConfigCmd
when (reuseCmdFire) {
  when (isExplicitClear) {
    clearPolicy()
  }.elsewhen (canStartPolicy) {
    startPolicy(pairCount)
  }.otherwise {
    // Malformed, busy, or unsafe positive config: consume as rejected.
    // Do not arm a new policy; clear any active policy.
    clearPolicy()
  }
}
```

Local transport consumption is distinct from policy acceptance. A positive
command starts policy only when `canStartPolicy`; rejected local commands are
still consumed to avoid a command-queue deadlock. No local ready path depends
on `io.out.ready`. The command is absent from `io.out.valid`, therefore cannot
allocate an RS entry. A resadd LOOP_WS encountered while policy is active
stalls only until older configured contexts drain; accepting it earlier would
overwrite current module-global `is_resadd` and change those contexts.

## E. State and descriptors

Final v1 state:

| state | meaning |
|---|---|
| `reuseActive` | policy owns the next eligible LOOP_WS sequence |
| `reusePairCount` | programmed total paired-I pair count |
| `reusePairIndex` | current pair number; parity selects slot |
| `reuseSecondConsumer` | next matching LOOP_WS is second consumer |
| `reuseDescriptorValid` | first-consumer descriptor snapshot is valid |

An optional `reuseFault` may exist only as simulation/debug state. It is not
architectural state and does not alter fallback. Policy snapshots:

* B DRAM address;
* B stride;
* `max_j`, `max_k`;
* `pad_j`, `pad_k`;
* B transpose.

`max_i` and `pad_i` are deliberately not compared. v1 software fixes I0 to two
and pairs consumers by sequence; I dimensions do not determine B slab identity.
The hardware still rejects a LOOP_WS outside the v1 shape contract before
enabling reuse. A future general policy must add I fields.

The exact RTL-checkable support predicate uses widened arithmetic:

```scala
val aRows = widen(max_i) * widen(max_k) * block_size.U
val bRows = widen(max_j) * widen(max_k) * block_size.U
val dimensionsNonzero = max_i =/= 0.U && max_j =/= 0.U && max_k =/= 0.U
val capacitySafe = dimensionsNonzero &&
  (aRows +& bRows) <= (max_addr / concurrent_loops).U

val firstConsumerSupported =
  capacitySafe &&
  configuredRealBAddress =/= 0.U &&
  (incomingAExSpadId === 1.U || incomingAExSpadId === 2.U) &&
  incomingBExSpadId === 0.U &&
  !incomingATranspose && !incomingBTranspose &&
  !incomingResadd
```

`widen` means a product/result width large enough to represent the full
unsigned multiplication and addition without truncation. Second-consumer
support repeats the same nonzero-address, A-ID-in-1/2, neutral-B-ID,
transpose, resadd, and capacity checks before descriptor matching.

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
3. preserve software's real B DRAM address;
4. override the selected context's neutral `b_ex_spad_id` with the slot;
5. snapshot the B descriptor;
6. allow existing `LOAD2`.

Second consumer:

1. require same descriptor and next paired-I position;
2. override the selected context's neutral `b_ex_spad_id` with the same slot;
3. set only that context's B DRAM address to zero;
4. let existing `LoopMatmulLdB` zero-address path suppress B loading;
5. execute reads the snapshotted slot from that context.

Pair completion increments `reusePairIndex`, clears
`reuseSecondConsumer`, and selects the alternate slot for the next pair.
After the last second consumer, clear `reuseActive`, count, index, and
descriptor-valid state.

## B-local address capacity proof

The canonical generated parameters are `DIM=16`, `BANK_NUM=4`,
`BANK_ROWS=4,096`, `ACC_ROWS=1,024`
(`software/gemmini-rocc-tests/include/gemmini_params.h:7-19`):

```text
total scratchpad rows = 4 banks * 4,096 rows = 16,384 rows
rows per context       = 16,384 / 2 = 8,192 rows
bytes per row          = DIM * sizeof(elem_t) = 16 bytes
bytes per context      = 8,192 * 16 = 131,072 bytes
```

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

| A slot | `addr_start` | A interval for 80x256 A slab |
|---:|---:|---|
| 1 | `0` | `[0, 1,280)` |
| 2 | `8,192` | `[8,192, 9,472)` |

Thus A and B intervals do not overlap, including when both IDs have same
parity. D/C live in accumulator addresses, not scratchpad addresses.
Different B slots are disjoint by 8,192 rows. Slot 2 ends at the 16,384-row
physical scratchpad limit.

Tail B slab uses `tile_J=4`, so its actual footprint is 1,024 rows and fits
inside the same reserved interval. Tail A slab uses `tile_I=3`, so it is
smaller. Total live A+B rows per slot are at most `1,280+1,536=2,816`,
below `8,192`; no A/B or slot overlap exists.

**Gate 8A: PASS.** Exact row intervals fit each 8,192-row context and isolate
A, B, D/C, and the alternate B slot. `131,072` is bytes per context, never
rows.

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

| Responsibility | Rolling-SW | Custom23 |
|---|---|---|
| J-major paired-I order | software | software |
| `a_ex_spad_id` | software selects existing A slot 1/2 | unchanged; software selects 1/2 |
| B pointer on second consumer | software passes NULL | software passes real pointer |
| `b_ex_spad_id` | software selects 1/2 | software passes neutral 0 |
| pair parity and slot | software | hardware |
| second LOAD2 suppression | NULL pointer from software | context address zeroed by hardware |
| mismatch fallback | software sequence | hardware keeps canonical defaults and clears policy |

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
| B address/stride mismatch | keep original fields and neutral slot; execute current LOOP_WS canonically; clear policy |
| `max_j/max_k` or `pad_j/pad_k` mismatch | same canonical fallback and clear |
| transpose | same canonical fallback and clear |
| resadd with no older configured context | same canonical fallback and clear |
| resadd with an older configured context | stall LOOP_WS until contexts drain, then canonical fallback and clear |
| invalid reserved bits or nonzero `rs2` | consume config locally, clear policy, do not arm |
| new positive policy config while active | consume as rejected, clear old policy, do not arm new policy |
| `pair_count=0` | consume locally and clear policy even while active |
| sequence early termination | software must issue explicit clear |
| accepted FLUSH_CMD | forward existing flush and clear policy |
| reset | clear all policy state |

Default LOOP_WS assignment first copies software's real B pointer and neutral
`b_ex_spad_id=0`. On fallback, hardware applies no reuse override. Current
LoopMatmul semantics map neutral ID 0 to the context's canonical `b_addr_end`
(`LoopMatmul.scala:987,1008`), so LOAD2 and execute use the same canonical
slot. This resolves fallback correctness: software must pass ID 0, not a
hardware-selected reuse slot. Already configured contexts retain earlier
snapshots when global policy clears.

## H. Reset, flush, busy, fence

Reset and explicit clear set `reuseActive=false`, counts/index to zero,
`reuseSecondConsumer=false`, and invalidate the descriptor. Debug-only fault
state, if implemented, also clears.

An explicit clear (`pair_count=0`) performs the same policy-state clear.
FLUSH_CMD clears policy state in the same accepted cycle before existing TLB
flush behavior continues. It must not clear unrelated loop or RS state beyond
existing flush semantics.

`reuseActive` is not added to `io.busy`; policy metadata is not accelerator
work. Final fence waits only for outstanding accelerator work and does not
clear policy. Normal completion auto-clears on the last pair. Early
termination must issue `REUSE_SCHED(0)` before or independently of the final
fence; fence alone is not cleanup.

## I. Assignment and ordering rules

* Build default LOOP_WS fields first, then apply reuse override to the selected
  loop context exactly once.
* Update policy state only on accepted local policy commands and LOOP_WS fire;
  config functs 9--13 never advance pair state.
* Give abort priority over pair advance. One cycle cannot both abort and
  advance.
* Never rewrite an already configured context. Policy selection happens before
  `loop_being_configured` is latched.
* Evaluate fallback from untouched default fields. Only a matching consumer
  receives `b_ex_spad_id` and optional `b_dram_addr=0` overrides.
* Use registered context fields for both generated load and execute requests.
  Already configured contexts never consult global pair state.
* Do not use global `is_resadd` as policy state. Current source has a shared
  resadd register; v1 policy must be disabled for resadd, or implementation
  must prove that shared state cannot overlap policy-supported WS work.

LOOP_WS materialization pseudocode:

```scala
when (loopWsFire) {
  val ctx = loop_being_configured
  val candidate = WireInit(ctx)

  // Decode current LOOP_WS into a combinational candidate. Do not read a
  // register after assigning it in this clocked block.
  assignDecodedLoopWsDefaults(candidate, ctx, cmd.bits.cmd)
  val incomingResadd = cmd.bits.cmd.rs2(2)
  val descriptorNow = descriptorFrom(candidate)

  // Canonical fallback is the default assignment.
  ctx := candidate
  is_resadd := incomingResadd // Safe because resaddDrainRequired has cleared.

  when (reuseActive) {
    val selectedSlot = 1.U + reusePairIndex(0)

    when (!reuseSecondConsumer) {
      when (firstConsumerSupported(candidate, incomingResadd)) {
        ctx.b_ex_spad_id := selectedSlot
        snapshotDescriptor(descriptorNow)
        reuseSecondConsumer := true.B
      }.otherwise {
        clearPolicy() // Canonical current LOOP_WS.
      }
    }.otherwise {
      when (secondDescriptorMatches(descriptorNow) &&
            secondConsumerSupported(candidate, incomingResadd)) {
        ctx.b_ex_spad_id := selectedSlot
        ctx.b_dram_addr  := 0.U

        when (reusePairIndex + 1.U === reusePairCount) {
          clearPolicy() // Last pair auto-clear.
        }.otherwise {
          reusePairIndex := reusePairIndex + 1.U
          reuseSecondConsumer := false.B
          invalidateDescriptor()
        }
      }.otherwise {
        clearPolicy() // Defaults preserve canonical load and slot.
      }
    }
  }

  ctx.configured := true.B
}

when (acceptedFlushCmd || reset.asBool) {
  clearPolicy()
}
```

Abort has priority over pair advance. Every branch writes pair state once.
Config functs 9--13 only populate `loop_being_configured`; they never mutate
pair state. `candidate` contains current LOOP_WS bits plus already registered
config 9--13 fields, so all checks and snapshots use current-cycle values.

## J. Implementation file plan

Production implementation would modify:

* `generators/gemmini/src/main/scala/gemmini/GemminiISA.scala`;
* `generators/gemmini/src/main/scala/gemmini/LoopMatmul.scala`;
* `generators/gemmini/software/gemmini-rocc-tests/include/gemmini.h`;
* `generators/gemmini/software/gemmini-rocc-tests/bareMetalC/tiled_matmul_ws_perf.c`
  or a
  separate focused test;
* Spike/libgemmini funct decode and model state.

Header ownership is explicit:

* authoritative parameter generator:
  `GemminiArrayConfig.generateHeader()` in
  `generators/gemmini/src/main/scala/gemmini/GemminiConfigs.scala:275-501`;
* elaboration writer:
  `generators/gemmini/src/main/scala/gemmini/Controller.scala:30`;
* generated file path:
  `GemminiConfigs.scala:97,504-525`, which writes
  `software/gemmini-rocc-tests/include/gemmini_params.h`;
* final C wrapper:
  `software/gemmini-rocc-tests/include/gemmini.h`, which includes generated
  `gemmini_params.h` and manually defines funct macros.

Current source does not generate `gemmini.h`; `generateHeader()` generates
`gemmini_params.h`. Production must add funct 23 to `GemminiISA.scala` and the
tracked final C wrapper. Parameter generator changes are needed only if a
generated capability macro is added.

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
* explicit clear while active;
* early termination followed by explicit clear;
* reset;
* flush;
* descriptor mismatch fallback;
* transpose fallback;
* resadd fallback;
* nonzero reserved-bit and nonzero-`rs2` reject/clear behavior;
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

* Full tracked-source search in Chipyard, Gemmini, and rocc-tests finds no
  active funct-23 definition or decode.
* `GemminiISA.scala:7-35`: active RISC funct assignments cover 0--22 and 126.
* `Controller.scala:94-104`: CISC classification is an explicit symbol list
  and does not include funct 23.
* `Controller.scala:131-160`: RoCC commands route through LoopConv and
  LoopMatmul before ReservationStation.
* `LoopConv.scala:1242-1253`: only funct 15--21 are local; other commands
  forward while no convolution loop is configured.
* `LoopMatmul.scala:851-862`: only LOOP_WS and config 9--13 are local today;
  unknown functs forward.
* `LoopMatmul.scala:900-948`: config and LOOP_WS acceptance write the selected
  registered context, including `b_dram_addr` and `b_ex_spad_id`.
* `LoopMatmul.scala:958-1016`: load and execute requests read registered
  contexts; execute uses that context's `b_ex_spad_id`.
* `LoopMatmul.scala:797,944,960-1013`: `is_resadd` is module-global; the
  specified drain rule prevents a resadd fallback from changing an older
  configured context.
* `LoopMatmul.scala:178-216`: zero B DRAM base suppresses LOAD2 generation.
* `LoopMatmul.scala:1104-1115`: completed head context and reset clear loop
  contexts.
* `Controller.scala:330`: busy is command, unroller, RS, and datapath work;
  no standalone policy state exists.
* `GemminiConfigs.scala:275-501,504-525` and `Controller.scala:30`: elaboration
  generates and writes `gemmini_params.h`, not `gemmini.h`.

### Twelve gate questions

1. **PASS** - funct 23 is unused across current tracked source.
2. **PASS** - Controller CISC symbol list excludes funct 23.
3. **PASS** - LoopConv consumes only 15--21 and forwards funct 23.
4. **PASS** - without new local decode, LoopMatmul forwards funct 23.
5. **DESIGN PASS; IMPLEMENTATION CHECK REQUIRED** - specified local decode
   excludes funct 23 from `io.out.valid`, so no RS entry can be allocated.
6. **PASS** - LOOP_WS acceptance snapshots B DRAM address and B slot into one
   of two registered contexts.
7. **PASS** - all later load/execute requests read the configured context;
   global pair advance cannot modify it.
8. **PASS** - `b_dram_addr==0` suppresses only LoopMatmulLdB LOAD2 generation.
9. **PASS** - execute retains B local address through snapshotted
   `b_ex_spad_id`.
10. **PASS** - actual 5x6x16 tile fits the exact 8,192-row context ranges.
11. **DESIGN PASS; IMPLEMENTATION CHECK REQUIRED** - reset, accepted flush,
    explicit clear, and final pair each have one defined policy-clear
    transition.
12. **DESIGN PASS; IMPLEMENTATION CHECK REQUIRED** - current busy ownership is
    verified at `Controller.scala:330`; specified `reuseActive` remains
    excluded. Final fence waits for work and does not extend or clear policy.

All source-audit questions are resolved. Runtime correctness, performance,
and PPA remain implementation validation, not design blockers.

## Unresolved items

No source-level design item remains unresolved. The recorded metric log is
external to Git, but source revision provenance is exact. Runtime Custom23
correctness, performance, and PPA remain implementation tests.

**DESIGN READY FOR IMPLEMENTATION**
