# Independent ARM7 Operation 6 Audit

## Executive assessment

The ARM7 software path from worker dispatch through operation 6, its setup transfer, its per-byte callback, and common completion is reconstructed from the extracted ARM7 image. The ARM9 baseline independently shows how the one-byte and 16-byte requests are built.

| Question | Assessment |
|---|---|
| Is operation 6's software execution path reconstructed? | **CONFIRMED**, from descriptor dispatch to callback and common completion. Runtime scheduling and hardware completion are not established. |
| Is the ARM7 callback's instruction-set state confirmed? | **CONFIRMED** ARM state. Its runtime pointer is `0x038028E4` (bit 0 clear), which maps to aligned source address `0x0238AACC`; the pointer is invoked with `BX` at `0x0238AA94`. |
| Is the hardware protocol understood? | **UNKNOWN / partially characterized**. Register widths, values, tests, and polling loops are confirmed; register names, external device behavior, and returned values are not. |
| Can the ARM9 16-byte result be explained structurally? | **CONFIRMED**: the descriptor requests 16 bytes, ARM7 invokes the data callback 16 times if each poll returns, and each invocation stores one byte. The setup path also sends a separate control sequence. Data meaning is unknown. |
| Most valuable next investigation | Capture a runtime trace of a single successful request with watchpoints on `0x040001A0`, `0x040001A2`, `0x04000188`, descriptor status, and `0x02116CA0`. |

The primary instruction evidence is in [evidence.txt](./evidence.txt), the function relationships and state are in [function_map.txt](./function_map.txt), and the complete three-register inventory is in [register_accesses.txt](./register_accesses.txt).

## Scope and method

- ARM7 input: [arm7.bin](../../jp-extract/arm7/arm7.bin), size `159,528` bytes. [arm7.yaml](../../jp-extract/arm7/arm7.yaml) gives base and entry `0x02380000`.
- ARM7 ranges were decoded independently from the original image with Capstone 5.0.7 in ARM mode. All listed ARM7 instruction addresses are four-byte aligned. Direct ARM `BL`/`B` edges and the actual indirect-call literals were checked, rather than assigning a state to a whole binary from one callback pointer.
- ARM9 overlay call chains were checked against the existing [baseline disassembly](../baseline-001/disassembly/_dsd_gap@main_0.s). Main-module ARM functions were spot-checked against the extracted ARM9 image.
- Runtime-to-source mapping used for ARM7 function pointers: `source = runtime - 0x01477E18`, as previously established for this investigation.
- This is static analysis. It does not prove that a hardware poll exits or that the system reaches a given request at runtime.

## 1. Instruction-set state

### ARM7

**CONFIRMED:** The relevant ARM7 functions execute in ARM state.

1. The ARM7 entry is `0x02380000`. Startup writes CPSR control values `0x13`, `0x12`, and `0x1F` at `0x0238003C`, `0x02380048`, and `0x02380060`; bit 5 (T) is clear in each value.
2. Startup executes `BX r1` at `0x023800E0`. The literal loaded into `r1` is `0x037F8000` at `0x02380110`, an even address.
3. ARM7 worker pointer literal `0x038032B8` at `0x0238A8B4` maps to `0x0238B4A0`, and event callback pointer `0x038031D4` at `0x0238A8BC` maps to `0x0238B3BC`; both low bits are clear.
4. Operation-6 callback pointer `0x038028E4` occurs at `0x0238AD54` (and also at `0x0238AA08`). It maps to `0x0238AACC`, is even, and is passed to the indirect `BX r6` at `0x0238AA94`.
5. Operation 6, its helper calls, the worker, and the completion path are linked by ARM `BL`/`B` instructions to aligned addresses. The event callback and worker pointers are independently consistent with ARM state.

An unrelated dynamic callback loaded from worker-object offset `+0x44` at `0x0238B6BC` has a runtime-dependent low bit. Its state is **UNKNOWN**, but it is not the statically selected operation-6 byte callback.

### ARM9

The baseline identifies `func_02055B24`, `func_02055E6C`, `func_0205605C`, `func_0205616C`, `func_02056A34`, and `func_0206879C` as ARM functions. The Overlay 16 functions `func_02086EC0`, `func_020C47C0`, `func_020C4564`, `func_020C4BD0`, `func_020C486C`, `func_020C4D24`, and `func_020C49E0` are marked as Thumb functions. Their `BL`/`BLX` edges in the baseline are consistent with interworking between the two states.

## 2. Dispatcher clarification and operation-6 path

`0x0238A914` is **not** the operation dispatcher. It is called by readiness helper `0x0238AA0C` with `(r0,r1)=(0,0x32)`. Its instructions operate on those inputs, call `0x0238A9B8`, test bit 0 of that helper's result, and update a state field. It does not read a descriptor operation number or branch through an operation table.

The actual operation dispatcher is in worker `0x0238B4A0`:

1. `0x0238B520` loads the descriptor pointer from `[r4]`, clears descriptor status at `[descriptor+0]`, and `0x0238B530` loads the operation number from `[r4+4]`.
2. `0x0238B534` loads the permission mask from `[descriptor+0x58]`; `TST` at `0x0238B53C` tests `1 << operation`. A clear permission bit writes status `3` at `0x0238B540–0x0238B544` and branches to common completion.
3. `0x0238B54C–0x0238B550` bounds the table index to `0..15`. The indexed branch table begins at `0x0238B558`; the entry for operation 6 is the branch at `0x0238B570` to `0x0238B5BC`.
4. At `0x0238B5BC–0x0238B5C4`, descriptor fields `+0x0C`, `+0x10`, and `+0x14` are loaded into `r0`, `r1`, and `r2`. `0x0238B5C8` calls operation-6 handler `0x0238ACEC`.
5. Operation 6 saves those arguments as `r6`, `r5`, and `r4`, respectively. It calls readiness helper `0x0238AA0C` at `0x0238ACFC`; if the helper returns zero, `BEQ` at `0x0238AD04` skips setup and payload transfer.
6. On readiness success, `0x0238AD08–0x0238AD2C` updates setup state and calls `0x0238ABF4`. This routine builds a setup word and invokes `0x0238AA48` with callback pointer `0x03802924`, mapping to `0x0238AB0C`. This is a separate setup/control transfer, not payload from descriptor `+0x0C`.
7. Operation 6 then calls `0x0238AA48` at `0x0238AD40` with `(r0,r1,r2)=(0,destination,count)` and callback pointer `0x038028E4`. `0x0238AA48` invokes the callback once per count unit through `BX r6` at `0x0238AA94`.
8. The callback at `0x0238AACC` reads a halfword from `0x040001A2`, stores one byte through its context's destination pointer, and advances that pointer by one.
9. The worker's normal completion block at `0x0238B660–0x0238B67C` calls `0x023865F8` with `(11,1,1)` and retries while the helper result is negative.

The worker's error branches set status `3` for a denied permission bit, an operation number above 15, or an unsupported table entry. Operation 6 itself has no visible destination validation or explicit size cap.

### Event callback handoff

The registration sequence at `0x0238A874–0x0238A87C` passes event 11 and pointer `0x038031D4` to registration helper `0x02386584`. That helper stores the pointer in the event-indexed table at `0x0238659C`. The event dispatcher loads the selected handler at `0x02386718` and invokes it with `BX r3` at `0x02386734`. The pointer maps to event callback `0x0238B3BC`, which checks `r0==11` and `r2!=0` at `0x0238B3C0–0x0238B3CC`, updates event/worker state, and calls helper `0x02384554` at `0x0238B490`.

The worker separately waits through helper `0x02384478` at `0x0238B508` before reaching descriptor dispatch. This supports an event-notify/worker-wait relationship, but the code does not directly call worker `0x0238B4A0` from callback `0x0238B3BC`; exact scheduler behavior remains **INFERRED**.

## 3. Readiness, setup, and byte-count behavior

### Readiness

`func_0238AA0C` calls `func_0238A914(0,0x32)`, then reads a state field. If it equals `4`, instructions `0x0238AA2C–0x0238AA34` change it to `6` and return zero. Otherwise the helper returns one. These are numeric state values; no semantic names are asserted.

`func_0238A914` uses an outer counter and calls `func_0238A9B8`; `func_0238A9B8` itself performs a one-unit transfer-helper call with callback `0x0238AB0C`, then a one-unit call with callback `0x0238AACC`. Thus the outer loop is bounded if the nested calls return, but the nested status polls have no timeout.

### Setup

`func_0238ABF4` reads a global mode at `[global+0x28]`, selects a word composition for modes 1, 2, or 3 (otherwise the default composition), and calls `0x0238AA48` with a stack-local source pointer and the write/control callback at `0x0238AB0C`. The callback reads a source byte, writes it as a halfword to `0x040001A2`, polls `0x040001A0`, and reads `0x040001A2`. The actual setup count depends on the global mode; it is separate from the requested payload count.

### Payload helper

`func_0238AA48` stores its arguments in a context, writes halfword `0xA040` to `0x040001A0`, and tests the requested count at `0x0238AA9C`. For count zero it bypasses the callback loop. For positive count, the loop polls `0x040001A0`, calls the supplied callback, decrements the count, and repeats. The callback at `0x0238AACC` independently polls `0x040001A0`; no timeout is visible in either loop.

Consequences directly supported by these instructions:

- Count zero is accepted by the loop. Readiness and setup still run, and the transfer helper performs its initial register write, but it does not call the payload callback.
- For a count of `N > 0`, exactly `N` callback invocations occur if each poll returns.
- Each payload callback performs one halfword read from `0x040001A2`, one byte store, and one destination-pointer increment.
- A request count is not capped inside ARM7 operation 6. A poll that never clears the tested bit can leave the worker blocked before completion; earlier byte stores, if any, are not rolled back.

## 4. ARM9 request construction

### One-byte operation-6 request

In the specified Overlay 16 path, `func_02086EC0` passes mode `0x1001` through `func_020C47C0` to `func_020C4564`. The relevant Thumb calls are at `0x02086EFA` (`C47C0`) and `0x020C47F4` (`C4564`).

`func_020C4564` calls `func_0205616C` at `0x020C4638` with `r0=0x1001`. In `func_0205616C`:

- `0x020561DC` calls `func_02055B24(0x1001)`.
- `0x02055B24` starts descriptor permission field `+0x58` at `0x203F` (`0x02055B4C`). For input `0x1001`, it computes `ip=1<<0x10=0x10000`; the `ip==0x10000` branch sets descriptor fields and ORs `0x40` and `0x4300` into the permission mask at `0x02055C14–0x02055C1C`. The resulting mask is `0x637F`; in particular bit `0x40` (operation 6's permission bit) is set.
- It first submits operation 2 at `0x020561FC`. Then `0x02056208` writes descriptor `+0x0C=0`, `0x02056214` writes `+0x10 = manager+0x120`, and `0x02056224` writes `+0x14=1`. Since the manager base is `data_02116B80 = 0x02116B80`, the destination is `0x02116CA0`. `0x02056228–0x0205622C` submits operation 6 with retry argument 1.

This is a distinct one-byte operation-6 request. Its descriptor `+0x0C` value is zero; the ARM7 callback does not use this field as the payload source.

### Sixteen-byte request

After the one-byte request succeeds, `func_020C4564` calls `func_020C4BD0` at `0x020C4674` with `r1=0`, `r2=sp+4`, and `r3=0x10`. `func_020C4BD0` has two operation-6 call sites (`0x020C4C18` and `0x020C4C56`), selected when `func_02056144` returns 2 or 1. Both construct the same relevant request arguments:

- Source argument: `0`.
- Final destination: caller-local buffer at `sp+4`.
- Requested count: `0x10`.
- Operation: `6`.
- Generic transfer type: `0`.

The generic path is `func_0205605C` -> `func_02055E6C` -> `func_02056A34` (main-module call at `0x02055F90`). `func_0205605C` records these request fields in the global transfer manager. `func_02055E6C` selects type 0, sets descriptor `+0x0C` from the source argument (zero), sets descriptor `+0x10` to `manager+0x120` (`0x02116CA0`), and sets `+0x14` to `min(remaining,0x100)`. Here remaining is 16, so the descriptor count is 16. After success it copies 16 bytes from staging memory to the final destination using `func_02065620`.

`func_02056A34` sends the request via `func_0206879C` with event number 11, operation number 6, and third argument 1. The call is at `0x02056AE8`; negative submission results retry at `0x02056AF0`. `func_0206879C` reads control at `0x04000184` and, when allowed, writes the encoded command at `0x04000188` (`base+4`). The descriptor itself is maintained in the ARM9 transfer manager; the FIFO call does not visibly pass a raw descriptor address.

The ARM7 does not use the zero `+0x0C` field as a byte source. It uses it as an input to setup routine `0x0238ABF4`; the payload bytes are read from `0x040001A2`.

### Other identified operation-6 request paths

| Path | Request shape and conditions | Destination/result handling |
|---|---|---|
| `func_020C486C` -> `func_020C4D24` -> `func_020C4BD0` | If `func_020C4E60` succeeds and the mode check returns 1 or 2, requests 8 bytes. `func_020C4D24` passes `r3=8`; `r1` is a value returned through its local output from `func_020C4E60`. | Generic type-0 path stages through `0x02116CA0`, then copies to `object+0x3C`. `func_020C486C` updates the caller's cursor and remaining count after success. No semantic meaning is inferred for the bytes. |
| `func_020C49E0` | First performs the preceding 8-byte `func_020C486C` subrequest. It then passes a runtime-derived count (`local_value >> object[0x45C]`) to `func_020C4BD0`; the mode check must again return 1 or 2. | Source is the value returned by `func_020C486C`; final destination is the function's second argument. Type 0 stages through `0x02116CA0`; each descriptor is at most `0x100` bytes. The exact count is runtime-dependent. |
| `func_020C48BC` and `func_020C4A80` | Both call `func_020C486C`; their success gates are visible in the baseline. | They therefore reach the same conditional 8-byte operation-6 subrequest before their own subsequent work. |

The full baseline's direct-call inventory shows the generic operation path in `func_02055E6C`, the direct one-byte path in `func_0205616C`, and `func_0205605C` call sites in the Overlay 16 routines. In the `func_020C4BD0` call sites, operation 6 is selected explicitly; nearby `func_020C4C78` call sites instead select operations 7 or 8. This is a static direct-reference result; it cannot rule out dynamically computed calls not represented as direct symbol references.

## 5. Register access and hardware interpretation

The exact access inventory, including access width, instruction, caller, value, and loop condition, is in [register_accesses.txt](./register_accesses.txt).

**CONFIRMED software behavior:**

- `0x040001A0` is accessed as a halfword by the generic helper and status polls. The code tests bit `0x80` and repeats while it is set.
- `0x040001A2` is accessed as a halfword. The operation-6 callback writes zero, polls, reads a halfword, and stores its low byte to memory with `STRB`.
- `0x040001A4` is accessed as a word in a separate helper/operation path. One loop repeats while bit `0x80000000` is set; another repeats while bit `0x00800000` is clear.
- The literal pools holding the three addresses are at `0x0238AAC8`, `0x0238AB08`, `0x0238AB58`, `0x0238ABBC`, `0x0238B1DC`, and `0x0238B2C4`.

**UNKNOWN hardware interpretation:** no hardware register name, peripheral meaning, transfer encoding, or guarantee that the high byte of a halfword is meaningful is established by these instructions. No actual register value or poll exit is available from static analysis.

## 6. Completion, errors, and timing

- ARM7 permission denial and unsupported operations set descriptor status `3` and go to common completion.
- An operation-6 readiness return of zero branches to the handler's return without calling setup or the payload helper. The worker then reaches common completion.
- A nonzero payload count does not itself impose a timeout. The `0x0238AA80` and `0x0238AADC` loops poll repeatedly without a visible counter or timer exit. The setup callback has a similar no-timeout poll at `0x0238AB34`.
- If those polls do not return, the worker cannot reach its event-11 completion call at `0x0238B674`. Partial destination writes are possible only if a later byte's poll stalls after earlier callbacks returned; this is a code-path possibility, not a confirmed runtime event.
- ARM9 `func_02056A34` retries negative FIFO submission results and waits for descriptor status. The exact scheduler and event service semantics are not named by code alone.

## 7. Changes from the earlier validation and residual unknowns

This independent pass confirms the key byte-transfer findings, and adds/corrects the following:

1. `0x0238A914` is explicitly distinguished from the operation dispatcher. The actual operation table is in worker `0x0238B4A0`, at `0x0238B54C–0x0238B594`.
2. The permission bit is traced from ARM9 initialization: input `0x1001` makes `func_02055B24` produce mask `0x637F`, including operation-6 bit `0x40`.
3. Setup routine `0x0238ABF4` has its own transfer-helper call using callback `0x0238AB0C`, before the operation-6 payload callback `0x0238AACC`.
4. The 16-byte request's `+0x0C=0` is a setup input, not a source buffer for the payload.

Remaining unknowns:

- The exact peripheral/hardware semantics of `0x040001A0`, `0x040001A2`, and `0x040001A4`.
- The hardware-provided halfword values and whether the polling loops complete on a real run.
- The runtime mode value consumed by `0x0238ABF4`, and therefore the exact number/content of setup bytes for a particular request.
- The precise scheduler/event behavior between `func_02056A34`, the ARM7 event callback, and the worker.
- The runtime count and data interpretation in the dynamic `func_020C49E0` path.
- The low bit of the unrelated callback loaded from worker object `+0x44` at `0x0238B6BC`.

## Preservation

New deliverables are limited to `REPORT.md`, `function_map.txt`, `register_accesses.txt`, and `evidence.txt` in this audit directory. No ROM, extracted file, YAML configuration, existing baseline, or pre-existing disassembly was modified.
