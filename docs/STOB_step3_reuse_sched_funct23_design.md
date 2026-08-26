# STOB Step 3: `XGEMMINI.REUSE_SCHED` Design

Status: **DESIGN NOT READY**. This document fixes the proposed v1 contract and
RTL shape, but implementation is blocked until the source checkout's remaining
integration questions and remote branch permissions are resolved.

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
6. **NO** - current source lacks a verified `contextsEmpty` signal and has
   shared `is_resadd`/allocation state; implementation must add guards and
   prove isolation.
7. **YES, conditionally** - zero base suppresses B loader; execute retains
   `b_ex_spad_id` mapping. Must verify generated context ordering.
8. **UNRESOLVED** - current source establishes two partitions and reserves
   context slots, but this checkout lacks the exact workload tile/config evidence
   needed for a source-only capacity proof.
9. **YES, conditionally** - nonzero address remains canonical; mismatch path
   must avoid writing zero into the context.
10. **YES by proposed state machine** - reset, clear, flush, and last-pair
    transitions are explicit; implementation proof remains.
11. **YES** - software fixes paired-I shape/order; RTL checks descriptor and
    supported flags. Outer I/J/K concepts are not inferred from one descriptor.
12. **UNRESOLVED** - existing rolling-SW traffic is documented, but exact
    overlap equivalence requires implementation and performance validation,
    explicitly outside this task.

Because questions 6, 8, and 12 remain unresolved from source alone, this gate
must not declare implementation readiness.

## Unresolved items

1. Prototype branch initially was absent locally and had to be fetched from
   origin; branch pointer creation succeeded locally.
2. `gemmini-rocc-tests` is nested under the Gemmini submodule, not a direct
   Chipyard submodule.
3. Pushes to all three origins failed because account `model3088` lacks write
   permission.
4. Exact capacity-safe tile evidence and exact Rolling-SW source location must
   be supplied by the prototype checkout owner.
5. Concurrent-context isolation and shared `is_resadd` interaction require
   implementation-level proof.

**DESIGN NOT READY**
