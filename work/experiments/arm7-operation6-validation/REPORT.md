# ARM7 Operation 6 — Instruction-Set Validation and Control-Flow Audit

## Executive conclusion

**CONFIRMED:** The relevant ARM7 code executes in ARM state, not Thumb state. This is established from the ARM7 entry metadata and startup code, the direct ARM branches between the worker and handlers, and the low bits of the runtime function pointers. In particular, callback pointer `0x038028E4` maps to source address `0x0238AACC` and has bit 0 clear. The registered event-11 callback `0x038031D4` maps to `0x0238B3BC`, also with bit 0 clear.

**CONFIRMED:** Operation 6 dispatches descriptor fields `+0x0C`, `+0x10`, and `+0x14` as arguments `(r0, r1, r2)`. After readiness and setup calls, the operation invokes a helper that calls the callback once per requested byte. The callback reads a halfword from `0x040001A2` and stores its low byte through the supplied destination pointer. The callback is not a block copy from descriptor `+0x0C`.

**CONFIRMED:** The operation-6 handler has no visible destination validation or size cap. Its transfer loop executes the requested count; the generic ARM9 type-0 path separately caps each descriptor at `0x100` bytes and loops for larger requests. The ARM9 callers identified here set the descriptor destination to `0x02116CA0`; the type-0 path then copies successful staged data to its caller-provided final destination.

**UNCONFIRMED:** The ROM establishes register access widths, values, masks, and polling behavior, but not the hardware names or intended semantics of `0x040001A0`, `0x040001A2`, or `0x040001A4`. It also cannot establish the value returned by the hardware or whether a particular runtime poll eventually completes.

The full mode-aware excerpts are in [critical_ranges_arm.txt](./critical_ranges_arm.txt). The additional decode for the `0x040001A4` polling helper is in [hardware_aux_arm.txt](./hardware_aux_arm.txt). Both were generated from the extracted [arm7.bin](../../jp-extract/arm7/arm7.bin) at load base `0x02380000`; the earlier linear listing is [arm7_full_arm_mode.txt](../arm7-mode0-investigation/disassembly/arm7_full_arm_mode.txt), and the ARM9 evidence is from [_dsd_gap@main_0.s](../baseline-001/disassembly/_dsd_gap@main_0.s).

## 1. ARM/Thumb state map

The ARM7 metadata gives `base_address = entry_function = 37,224,448 = 0x02380000`. Startup at `0x02380000` is an ARM instruction stream. It writes CPSR control values `0x13`, `0x12`, and `0x1F` at `0x0238003C–0x02380068`; each has CPSR T bit 5 clear. Startup then executes `BX r1` at `0x023800E0` with a literal target `0x037F8000`, whose bit 0 is also clear.

| Runtime function pointer | Source address under `runtime = source + 0x01477E18` | Evidence | State |
|---|---:|---|---|
| `0x038032B8` | `0x0238B4A0` | Literal at `0x0238A8B4`; loaded at `0x0238A858` and passed to helper `0x0238423C` as its `r1` argument. | ARM, bit 0 clear |
| `0x038031D4` | `0x0238B3BC` | Literal at `0x0238A8BC`; loaded at `0x0238A874`, then registered for event 11 by `0x02386584` at `0x0238A87C`. | ARM, bit 0 clear |
| `0x038028E4` | `0x0238AACC` | Literal at `0x0238AD54`; loaded by `0x0238AD30` into `r3`, passed to `0x0238AA48`, and invoked by `BX r6` at `0x0238AA94`. | ARM, bit 0 clear |

The operation-6 handler and transfer helper are reached by ordinary ARM `BL` instructions from the worker/handler code. The event callback is invoked indirectly by the event dispatcher (`BX r3` at `0x02386734`); its registered pointer is the even runtime address above. The callback-specific indirect call at `0x0238AA94` is resolved to the even `0x038028E4` pointer.

The worker also has a separate dynamic callback at `0x0238B6C8`, loaded from worker object `+0x44`. Its low bit is runtime data and is not resolved by this audit. That does not affect the operation-6 byte callback, whose pointer is statically available and ARM-state.

**Classification: CONFIRMED** for the listed operation-6, worker, and event-handler code. The dynamic worker callback’s state remains **UNCONFIRMED**.

## 2. Mode-aware disassembly excerpts

The excerpts below are ARM-mode decodes from the binary. Literal pools are kept separate from code in the generated listing; they are not interpreted as instructions.

### Startup and callback pointer

```text
0238003C: mov r0, #0x13
02380040: msr cpsr_c, r0
...
023800E0: bx r1                  ; target literal 0x037F8000, bit 0 clear
...
0238AD30: ldr r3, [pc, #0x1c]   ; literal at 0x0238AD54 = 0x038028E4
0238AD34: mov r1, r5            ; destination argument
0238AD38: mov r2, r4            ; requested count
0238AD3C: mov r0, #0
0238AD40: bl 0x0238AA48
```

### Operation-6 dispatch and completion

```text
0238B534: ldr r1, [r3, #0x58]
0238B53C: tst r1, r0, lsl r2    ; test permission bit 1 << operation
0238B54C: cmp r2, #0xf
...
0238B570: b 0x0238B5BC          ; table entry for operation 6
0238B5BC: ldr r0, [r3, #0x0c]
0238B5C0: ldr r1, [r3, #0x10]
0238B5C4: ldr r2, [r3, #0x14]
0238B5C8: bl 0x0238ACEC
...
0238B660: mov r6, #0xb
0238B668: mov r0, r6
0238B66C: mov r1, #1
0238B670: mov r2, #1
0238B674: bl 0x023865F8
0238B67C: blt 0x0238B668
```

### Byte loop and callback

```text
0238AA58: stmib r5, {r0, r1}    ; callback context stores destination at +8
0238AA5C: strh r8, [r4]         ; halfword value 0xA040
0238AA60: mov r7, r2            ; requested byte count
...
0238AA80: ldrh r0, [r4]         ; read 0x040001A0
0238AA84: tst r0, #0x80
0238AA88: bne 0x0238AA80
0238AA8C: mov r0, r5            ; callback context
0238AA94: bx r6                 ; callback pointer = 0x038028E4
0238AA98: sub r7, r7, #1
0238AA9C: cmp r7, #0
0238AAA0: bne 0x0238AA70

0238AACC: ldr r1, [pc, #0x34]   ; 0x040001A2
0238AAD0: mov r2, #0
0238AAD4: strh r2, [r1]
0238AAD8: sub r2, r1, #2        ; 0x040001A0
0238AADC: ldrh r1, [r2]
0238AAE0: tst r1, #0x80
0238AAE4: bne 0x0238AADC
0238AAEC: ldr r1, [r0, #8]      ; current destination
0238AAF0: ldrh r2, [r2]         ; read halfword from 0x040001A2
0238AAF4: strb r2, [r1]         ; store low byte
0238AAFC: add r1, r1, #1
0238AB00: str r1, [r0, #8]      ; advance destination
```

The helper’s callback context is the pointer in `r5`; `STMIB` stores incoming `r1` at context `+8`, and the callback reads and advances that field. Consequently the byte store is through the descriptor destination, even though the callback itself receives the context pointer rather than the destination as its first argument.

## 3. Operation-6 call graph and register flow

```text
ARM9 func_02056A34 (0x02056A34)
  -> event 11 submission / wait
  -> ARM7 registered event callback (runtime 0x038031D4)
     -> source func_0238B3BC (0x0238B3BC)
        -> worker synchronization object
        -> ARM7 worker func_0238B4A0 (0x0238B4A0)
           -> permission test: descriptor[0x58] & (1 << descriptor[4])
           -> operation-6 table branch at 0x0238B570
           -> func_0238ACEC (0x0238ACEC)
              -> readiness func_0238AA0C (0x0238AA0C)
                 -> polling/setup routine func_0238A914
              -> setup func_0238ABF4 (0x0238ABF4)
              -> transfer helper func_0238AA48 (0x0238AA48)
                 -> callback runtime pointer 0x038028E4
                    -> source func_0238AACC (0x0238AACC)
                       -> read 0x040001A2; byte store via context[+8]
           -> event-11 notification at 0x0238B660–0x0238B67C
```

| Stage | Address / state | Inputs and operation | Branch or memory evidence |
|---|---|---|---|
| Event-11 callback registration | `0x0238A874–0x0238A87C`, ARM | `r0=11`; `r1=0x038031D4`; calls `0x02386584`. | Pointer maps to `0x0238B3BC`, ARM. |
| Event handler | `0x0238B3BC`, ARM | Accepts only `r0==11` and `r2!=0`; updates the registered worker state and calls helper `0x02384554`. | Tests at `0x0238B3C0–0x0238B3CC`; state writes through pointer loaded at `0x0238B3D0`. |
| Worker wake/dispatch | `0x0238B4A0`, ARM | Wait-side helper at `0x0238B508`; reads descriptor pointer and operation at `0x0238B520–0x0238B530`. | Permission mask at descriptor `+0x58`, tested at `0x0238B534–0x0238B548`. |
| Operation 6 | `0x0238B570–0x0238B5C8`, ARM | Loads `+0x0C` to `r0`, `+0x10` to `r1`, and `+0x14` to `r2`; calls `0x0238ACEC`. | Direct table branch and loads. |
| Readiness | `0x0238ACFC`, ARM | Calls `0x0238AA0C`; if return is zero, branches to return at `0x0238AD44`. | `CMP r0,#0` / `BEQ` at `0x0238AD00–0x0238AD04`. |
| Setup | `0x0238AD08–0x0238AD2C`, ARM | Preserves descriptor `+0x0C` input in `r6`; computes a state value using it and count `r4`, then calls `0x0238ABF4`. | Stores computed value at global/control pointer `+4` at `0x0238AD28`. |
| Byte loop | `0x0238AA48`, ARM | Receives destination in `r1`, count in `r2`, callback in `r3`; calls callback with context `r5`. | `BX r6` at `0x0238AA94`; `r7` count loop at `0x0238AA98–0x0238AAA0`. |
| Callback | `0x0238AACC`, ARM | Clears `0x040001A2`, polls `0x040001A0`, reads `0x040001A2`, stores one byte, advances destination. | Instructions at `0x0238AAD4–0x0238AB00`. |
| Completion | `0x0238B660`, ARM | Sends event 11 with `(r0,r1,r2)=(11,1,1)` and retries while helper returns negative. | `0x0238B668–0x0238B67C`. |

The event callback and worker use the same control object: the event path calls `0x02384554`, while the worker waits through `0x02384478` at `0x0238B508`. Their producer/consumer relationship is **PROBABLE** from these paired call paths; the exact scheduler primitive semantics are not named by this ROM evidence.

## 4. Descriptor fields and transfer bounds

| Descriptor field | Validated use | Classification |
|---|---|---|
| `+0x0C` | Loaded into `r0` at `0x0238B5BC`; operation 6 preserves it in `r6` and passes it to setup routine `0x0238ABF4`. It is not dereferenced as the per-byte payload source in callback `0x0238AACC`. | **CONFIRMED** role as setup input; semantic meaning beyond that is **UNCONFIRMED**. |
| `+0x10` | Loaded into `r1`; passed to `0x0238AA48`, stored in callback context `+8`, then used as the byte-store address and incremented. | **CONFIRMED** destination pointer. |
| `+0x14` | Loaded into `r2`; becomes loop count `r7` in `0x0238AA48`; decremented once after each callback invocation. | **CONFIRMED** requested byte count. |
| `+0x58` | Worker tests bit `1 << operation` at `0x0238B534–0x0238B53C`. If clear, descriptor status `+0` is set to `3`. | **CONFIRMED** operation permission mask. |

- No destination range, alignment, or pointer validity check appears in operation 6 or `0x0238AA48`.
- No operation-6 internal size cap appears. The helper loops over the supplied count.
- A zero count is not rejected: operation 6 still runs readiness/setup and calls `0x0238AA48`, but its count test at `0x0238AA9C` bypasses the callback loop. The helper’s initial register write still occurs.
- If readiness returns failure, operation 6 skips the transfer helper. The readiness routine calls `0x0238A914`; `0x0238AA0C` checks the resulting state, changes value `4` to `6` when equal, and returns zero in that case.
- The status polls at `0x0238AA80`, `0x0238AADC`, `0x0238AB34`, `0x0238AB6C`, and `0x0238B188` have no visible timeout. If a data-ready poll at `0x0238AADC` stalls after earlier loop iterations, earlier byte stores remain in memory. The worker cannot reach its completion notification until the callback returns. This partial-write scenario is **PROBABLE**, conditional on runtime hardware status.
- ARM9 generic type-0 requests cap each descriptor count at `0x100` in `func_02055E6C` (`0x02055E6C`, `r5=0x100`, then `min(remaining,r5)`). The ARM9 loop advances pointers and remaining count after each successful descriptor, so a logical request larger than `0x100` can produce multiple descriptors. This is an ARM9 limit, not an ARM7 operation-6 limit.

## 5. ARM9 operation-6 caller inventory

The call-site scan found two direct callers of `func_02056A34` that can select operation 6: the generic request loop `func_02055E6C` and `func_0205616C`. The other direct operation calls in `func_02055E6C` are a retry operation 9 only for transfer type 2; `func_0205616C` also submits operation 2. Six Overlay 16 call sites invoke `func_0205605C`; only the two sites in `func_020C4BD0` set operation 6. The remaining call sites set operations 2, 7, or 8.

| Caller path | Conditions | Requested size | Descriptor destination | Final destination / split behavior |
|---|---|---:|---|---|
| `func_0205616C` (`0x0205616C`) | Directly submits operation 6 after operation 2. | `1` byte. | Explicitly writes descriptor `+0x10 = manager+0x120 = 0x02116CA0`; descriptor `+0x0C=0`. | Direct descriptor request; no generic type dispatch. The one-byte staging request is followed by the function’s normal completion handling. |
| `func_02055E6C` (`0x02055E6C`) via `func_0205605C` (`0x0205605C`) | Request operation field is 6 and transfer type field is 0. | Runtime total; each descriptor is `min(remaining,0x100)`. | Writes `manager+0x120 = 0x02116CA0` into descriptor `+0x10`. | On success, copies staged bytes to manager `+0x20` (the runtime final destination); loops for further chunks when bytes remain. |
| `func_020C4564` (`0x020C4564`) → `func_020C4BD0` (`0x020C4BD0`) → `func_0205605C` | Setup path succeeds and `func_02056144` yields `1` or `2`; both branches in `func_020C4BD0` submit operation 6 with type 0. | `0x10` bytes. | `0x02116CA0`. | Final destination is the caller’s stack buffer at `sp+4`. `func_020C4564` first calls `func_0205616C`, which separately requests one byte to the staging address. |
| `func_020C486C` (`0x020C486C`) → `func_020C4D24` (`0x020C4D24`) → `func_020C4BD0` → `func_0205605C` | `func_020C4E60` succeeds and the `func_020C4BD0` configuration check yields `1` or `2`. | `8` bytes. | `0x02116CA0`. | Final destination is the context object field at `object+0x3C`. This nested path is reachable from `func_020C48BC`, `func_020C49E0`, and `func_020C4A80` via their calls to `func_020C486C`. |
| `func_020C49E0` (`0x020C49E0`) → `func_020C4BD0` → `func_0205605C` | Its preceding `func_020C486C` succeeds; configuration check yields `1` or `2`. The `func_020C49BC` wrapper requires a non-null global pointer and nonzero second argument. | Runtime-derived count: value produced through `func_020C486C`, shifted by the context value at `+0x45C`; per descriptor at most `0x100`. | `0x02116CA0`. | Final destination is the second argument passed to `func_020C49BC`; runtime-supplied. Multiple chunks are possible. |

The `func_020C49BC` path is called from `func_02086F54` (two sites), `func_0208725C` (two), `func_020A6510` (two), and `func_020C1114` (two). These wrappers share the same destination provenance: the second argument to `func_020C49BC`, not a statically fixed address.

All statically identified operation-6 submissions in this inventory either explicitly set descriptor destination `0x02116CA0` (`func_0205616C`) or use type 0, for which `func_02055E6C` sets that same staging destination. The final destination is a separate caller-provided pointer or stack/object location. **CONFIRMED for the identified call sites**; this does not prove that no future/runtime-created descriptor outside the statically traced call sites can differ.

## 6. Hardware-register access inventory

The table gives instruction addresses and direct software behavior. All instructions are ARM state. “Poll condition” describes the branch condition; it does not assign a hardware meaning to the bit.

| Address | Register | Access / width | Value or mask | Control-flow effect |
|---:|---:|---|---|---|
| `0x0238AA5C` | `0x040001A0` | Write, halfword | `0xA040` from literal-loaded `r8` | Transfer-helper setup; unconditional. |
| `0x0238AA7C` | `0x040001A0` | Write, halfword | `0xA000` | Conditional `STREQ` when the helper’s state counter reaches zero. |
| `0x0238AA80` | `0x040001A0` | Read, halfword | Test mask `0x80` at `0x0238AA84` | Repeat read while the masked bit is nonzero (`BNE` at `0x0238AA88`). |
| `0x0238AAB4` | `0x040001A0` | Write, halfword | `0` | Conditional `STREQ` when the helper state word is zero. |
| `0x0238AADC` | `0x040001A0` | Read, halfword | Test mask `0x80` at `0x0238AAE0` | Callback repeats read while nonzero (`BNE` at `0x0238AAE4`). |
| `0x0238AB34` | `0x040001A0` | Read, halfword | Test mask `0x80` at `0x0238AB38` | Register helper repeats read while nonzero (`BNE` at `0x0238AB3C`). |
| `0x0238AB6C` | `0x040001A0` | Read, halfword | Test mask `0x80` at `0x0238AB70` | Compare helper repeats read while nonzero (`BNE` at `0x0238AB74`). |
| `0x0238AAD4` | `0x040001A2` | Write, halfword | `0` | Unconditional callback write before readiness poll. |
| `0x0238AAF0` | `0x040001A2` | Read, halfword | Read value then `STRB` to destination at `0x0238AAF4` | One byte is stored; only the low 8 bits reach memory because the store is byte-width. |
| `0x0238AB20` | `0x040001A2` | Write, halfword | Zero-extended byte loaded from `[r1]` at `0x0238AB1C` | Unconditional helper write. |
| `0x0238AB44` | `0x040001A2` | Read, halfword | Value saved as a halfword on stack at `0x0238AB48` | No branch depends directly on this read. |
| `0x0238AB64` | `0x040001A2` | Write, halfword | `0` | Unconditional compare-helper setup. |
| `0x0238AB80` | `0x040001A2` | Read, halfword | Mask to `0xFF` at `0x0238AB88`; compare with source byte at `0x0238AB8C` | Mismatch clears a state field and may set status at `0x0238AB94–0x0238ABA8`. |
| `0x0238B188` | `0x040001A4` | Read, word | Test mask `0x80000000` at `0x0238B18C` | Repeat read while the masked bit is nonzero (`BNE` at `0x0238B190`). Helper `0x0238B184`, called by operation 3. |
| `0x0238B2A4` | `0x040001A4` | Write, word | Computed `r0` | Operation 3 writes the value unconditionally after setup. |
| `0x0238B2A8` | `0x040001A4` | Read, word | Test mask `0x800000` at `0x0238B2AC` | Repeat read while the masked bit is zero (`BEQ` at `0x0238B2B0`). |

Calling-function map: the `0x0238AA5C–0x0238AAB4` accesses are in the helper beginning at `0x0238AA48`; `0x0238AADC` is in the callback beginning at `0x0238AACC`; `0x0238AB34` is in the helper beginning at `0x0238AB0C`; and `0x0238AB6C` is in the helper beginning at `0x0238AB5C`. The `0x040001A2` accesses at `0x0238AAD4` and `0x0238AAF0` are in the `0x0238AACC` callback; those at `0x0238AB20` and `0x0238AB44` are in the `0x0238AB0C` helper; those at `0x0238AB64` and `0x0238AB80` are in the `0x0238AB5C` helper. The `0x040001A4` read at `0x0238B188` is in the helper beginning at `0x0238B184`, called by operation 3 at `0x0238B288`; the accesses at `0x0238B2A4` and `0x0238B2A8` are in operation 3 beginning at `0x0238B27C`.

The `0x040001A4` helper also writes bytes through adjacent address `0x040001A1` at `0x0238B19C–0x0238B1D4`; this is included as adjacent-block evidence, not assigned a hardware name. The exact address constants are present in ARM7 literal pools at `0x0238AAC8`, `0x0238AB08`, `0x0238AB58`, `0x0238ABBC`, `0x0238B1DC`, and `0x0238B2C4`.

### Software-proven versus hardware interpretation

- **CONFIRMED software behavior:** halfword accesses to `0x040001A0` and `0x040001A2`; word accesses to `0x040001A4`; the values, masks, and branch conditions in the table; absence of visible timeout in these polling loops.
- **CONFIRMED data-width behavior:** the operation-6 callback reads a halfword at `0x040001A2`, then stores one byte through the descriptor destination. The store truncates to the low byte. Another helper explicitly masks a read to `0xFF`.
- **UNCONFIRMED hardware semantics:** register names, whether a status bit means “ready” or another state, whether the halfword’s high byte is meaningful, and what external device/data source produces a value.
- **UNCONFIRMED runtime behavior:** whether any given poll exits, whether a transfer completes, and the actual sequence of data values.

## 7. Error, timeout, and synchronization behavior

1. The worker tests `descriptor[0x58] & (1 << operation)` at `0x0238B534–0x0238B53C`. A missing permission bit sets descriptor status `+0` to `3` at `0x0238B540–0x0238B544`; operation values above 15 and unsupported table entries also set status `3`.
2. Operation 6 itself has no visible destination validation, explicit count rejection, or size cap.
3. If readiness helper `0x0238AA0C` returns zero, `0x0238ACEC` exits without calling the transfer helper. Its state check changes value `4` to `6`; these are observed numeric states, not named error codes.
4. The status-poll loops have no timeout. A stuck bit can block the worker before it reaches the event-11 completion submission.
5. On the normal path the worker sends event 11 using `(11,1,1)` at `0x0238B660–0x0238B674`, retrying on a negative result. On ARM9, `func_02056A34` submits event 11 and waits for completion. The static code supports the request/notification sequence; actual scheduling and hardware completion remain runtime-dependent.

## 8. Differences from the previous investigation

- The previous report used an ARM-mode linear decode for the whole ARM7 binary. This validation independently decoded the specified code from `arm7.bin` with Capstone 5.0.7 in ARM mode and preserved function boundaries and literal pools in [critical_ranges_arm.txt](./critical_ranges_arm.txt).
- The relevant callback pointer was not merely assumed from a nearby address: the literal at `0x0238AD54` is exactly `0x038028E4`; subtracting the established mapping offset gives `0x0238AACC`. Its low bit is clear.
- The event-11 callback and worker pointers were verified independently from literals at `0x0238A8BC` and `0x0238A8B4`, respectively; both map to even source addresses.
- The audit found the additional `0x040001A4` polling read at `0x0238B188` in helper `0x0238B184`, not just the operation-3 read/write pair at `0x0238B2A4–0x0238B2B0`.
- Literal-pool words that the old linear listing rendered as conditional ARM instructions are marked as data in the new mode-aware listing.

## 9. Remaining uncertainties

- No hardware name is asserted: this audit establishes the software access patterns but does not establish the three registers' hardware meanings.
- The exact semantic role of descriptor `+0x0C` beyond its use as an input to setup helper `0x0238ABF4` is unresolved.
- Hardware-provided data values and poll completion are runtime-dependent.
- The worker’s dynamic callback loaded from object `+0x44` at `0x0238B6C8` is not statically assigned an execution state by this audit.
- The event callback and worker calls strongly indicate a wait/notify relationship, but the exact behavior of helper routines `0x02384554` and `0x02384478` is not named in the ROM evidence.

No ROM, extraction, baseline, configuration, symbol, relocation, or pre-existing disassembly file was modified. Only the requested validation report and new disassembly outputs were created under `work\experiments\arm7-operation6-validation\`.
