# Operation 6: 16-byte data origin and semantic trace

## Executive conclusion

**CONFIRMED:** The 16-byte request is built by `func_020C4564` and ultimately targets the ARM9 staging buffer `0x02116CA0`. The ARM7 operation-6 byte callback at `0x0238AACC` does not copy from the descriptor source pointer. For each requested byte, it writes halfword zero to `0x040001A2`, polls `0x040001A0`, reads a halfword from `0x040001A2`, stores its low byte through the supplied destination pointer, and advances that pointer. Thus, on the ordinary path where readiness and all polls complete, the 16 output bytes are 16 successive low-byte samples from the memory-mapped interface at `0x040001A2`.

The binary does **not** identify the hardware device, the meaning of its returned values, or whether the high byte of each halfword has any meaning. The source is not an ARM7 software buffer or a CPU copy from the descriptor's `+0x0C` field. The `+0x0C` input contributes to setup/control state; payload bytes come from the register read in the callback.

The 16-byte ARM9 destination is a stack buffer at `sp+4` in `func_020C4564`. The call sequence beginning at `0x020C4694` passes it to `func_020C46F0`, which compares bytes `0..7` with the literal bytes `53 45 47 41 53 45 47 41` (`"SEGASEGA"`), and, if equal, compares the word at offset `+8` with the caller's word at context `+4`. Bytes `12..15` are not read by this consumer. The raw buffer is not copied into a persistent object in this path; the comparisons affect subsequent branching/state updates.

The tagged 16-byte representation built by `func_020C442C` / `func_020C4464` is a separate format. Its first byte selects byte-payload versus halfword-payload handling in `func_020C44BC`. No instruction-level data-flow edge connects the operation-6 stack buffer to those constructors, the converter, or the all-zero test.

**Important caveat:** All 16 bytes are not guaranteed to be freshly written. The ARM7 worker clears descriptor status to zero before dispatch. If operation 6's readiness helper returns zero, the handler skips setup and payload transfer but does not set an error status; common completion still runs. ARM9 treats status zero as success and the type-0 path can copy the staging area to the stack buffer. `func_02067280` invalidates cache lines; it does not initialize them. In this branch, copied bytes may therefore be stale. Separately, a hardware poll can stall indefinitely, potentially after some bytes have been written, preventing normal completion.

## Evidence scope

- ARM7 evidence: `work/experiments/arm7-operation6-validation/critical_ranges_arm.txt`, `hardware_aux_arm.txt`, and the independent audit's `evidence.txt` / `register_accesses.txt`.
- ARM9 main evidence: `work/experiments/baseline-001/disassembly/_dsd_gap@main_0.s`.
- Overlay call-chain context used by earlier investigation: `work/experiments/overlay-callback-audit/disassembly/_dsd_gap@ov016_0.s`.
- This report is static analysis. It does not claim that a poll exits on a real run or assign a semantic name to the peripheral.

## 1. Backward trace: ARM9 result to ARM7 source

### Request construction and staging

1. `func_020C4564` first calls `func_0205616C` with mode `0x1001` at `0x020C4638`. That helper submits an operation-2 request, then an operation-6 request with descriptor source `+0x0C = 0`, destination `+0x10 = manager+0x120 = 0x02116CA0`, and count `+0x14 = 1` (`0x020561D4–0x0205622C`). The one-byte output is not read by `func_0205616C`; it is followed by the separate 16-byte request.
2. After the one-byte setup request succeeds, `func_020C4564` passes `(source=0, destination=sp+4, size=0x10)` to `func_020C4BD0` at `0x020C4662–0x020C4674`.
3. `func_020C4BD0` selects operation 6 when `func_02056144` returns 1 or 2. At `0x020C4BFE–0x020C4C18` or `0x020C4C3C–0x020C4C56`, it passes operation `6`, request argument `1`, and transfer type `0` to `func_0205605C`, preserving source, destination, and size in its register arguments.
4. `func_0205605C` records those values in the ARM9 transfer manager and invokes `func_02055E6C`. For transfer type 0, `func_02055E6C` uses staging pointer `manager+0x120 = 0x02116CA0`, sets descriptor `+0x0C` to the request source (`0` here), `+0x10` to the staging pointer, and `+0x14` to `min(remaining, 0x100)`. Here the chunk is `0x10`.
5. `func_02056A34` submits event 11 with operation 6 and waits for descriptor status. On status zero it reports success. In the type-0 path, `func_02055E6C` then copies 16 bytes from `0x02116CA0` to the final destination `sp+4` using `func_02065620` in the block beginning at `0x02055FC0`.

### ARM7 transfer and byte source

6. ARM7 worker `0x0238B4A0` clears descriptor status at `0x0238B520–0x0238B528`. It tests the operation permission bit and branches through the operation-6 entry at `0x0238B570`. At `0x0238B5BC–0x0238B5C8`, descriptor fields `+0x0C`, `+0x10`, and `+0x14` are loaded into `r0`, `r1`, and `r2`, then passed to handler `0x0238ACEC`.
7. `0x0238ACEC` saves those arguments as setup input, destination, and count. It calls readiness helper `0x0238AA0C`; if the result is zero, `BEQ 0x0238AD44` skips both setup and payload transfer. Otherwise it calls setup `0x0238ABF4`, then `0x0238AA48` with destination in `r1`, count in `r2`, and callback pointer `0x038028E4` (runtime mapping to `0x0238AACC`).
8. `0x0238AA48` performs a loop for the supplied count. It polls `0x040001A0` at `0x0238AA80–0x0238AA88`; if bit `0x80` is set, it repeats. It invokes the callback through `BX r6` at `0x0238AA94`, decrements the count at `0x0238AA98`, and repeats until zero.
9. Callback `0x0238AACC`:
   - `0x0238AAD4`: `STRH 0,[0x040001A2]`.
   - `0x0238AADC–0x0238AAE4`: poll halfword `0x040001A0`, repeat while bit `0x80` is set.
   - `0x0238AAF0`: `LDRH` from `0x040001A2`.
   - `0x0238AAF4`: `STRB` the low byte to the callback context's destination pointer.
   - `0x0238AAFC–0x0238AB00`: increment and save that pointer.
10. After the handler returns, the worker reaches common event-11 notification at `0x0238B660–0x0238B67C`. ARM9's event path completes, checks descriptor status, and returns success only when status is zero.

### Is a full fresh 16-byte write guaranteed?

No. The count loop gives exactly 16 callback invocations only if readiness succeeds and every status poll exits. The readiness-zero path is a distinct case: descriptor status was set to zero before dispatch, the handler returns without writing any payload bytes or changing status, and common completion still occurs. The ARM9 status check can interpret that unchanged zero as success and copy the staging bytes. Because the preceding `func_02067280` is a cache invalidate loop (`MCR p15,... c7,c6,1`), not a clearing routine, this path does not prove that the copied bytes were produced by this request. A later payload-poll stall can also leave a partial staging write, but the worker will not reach common completion while blocked.

## 2. Forward trace: ARM9 output consumer

The 16-byte operation-6 result lands at `sp+4` in `func_020C4564`. On a successful return from `func_020C4BD0`, the call sequence beginning at `0x020C4694` passes that address to `func_020C46F0`.

`func_020C46F0` does the following:

1. Calls `func_02003F38` with the constant at `data_020F574C` and a count of 8. `func_02003F38` compares bytes and returns zero on equality. The constant at `0x020F574C` is exactly `53 45 47 41 53 45 47 41` (ASCII `"SEGASEGA"`). Thus result bytes `0..7` are compared against those eight literal bytes.
2. If the eight bytes differ, it returns `1` immediately.
3. If equal, it compares `func_020C4564` context field `+4` with a 32-bit load from result offset `+8`. If they differ, it returns `2`.
4. If they match, it calls `func_020C5E70(0x320)` and maps that result to `1` or `0`.

`func_020C4564` treats return values `1` and `2` as the branch that bypasses the later `func_020C5BDC(0x320)` check; other results take that check and update context field `+0x30`. Both paths then call `func_020C5CB8(0x320)` and update context field `+0x45C`. The raw result pointer is not passed onward. No consumer in this path reads result offsets `+0x0C..+0x0F`.

**Meaning boundary:** the code proves a byte-pattern comparison and a word comparison. It does not prove that the bytes identify a device, represent a serial number, or encode any other named object. `"SEGASEGA"` is an exact literal match, not a semantic interpretation.

## 3. Relationship to the tagged 16-byte helpers

The helpers at `0x020C43F0–0x020C4538` operate on a distinct 16-byte layout:

- `func_020C43F0` clears 2 bytes at offsets `0..1` and 14 bytes at offsets `2..15`.
- `func_020C442C` clears the object, then, if its payload pointer is non-null, writes tag `1` at offset `0` and up to 12 nonzero source bytes at offsets `2..13`. Offset `1` and unused tail bytes remain zero.
- `func_020C4464` clears the object, then, if its payload pointer is non-null, writes tag `2` at offset `0` and up to six nonzero halfwords at offsets `2,4,6,8,10,12`. Offset `1` and offsets `14..15` remain zero.
- `func_020C44BC` reads byte `0`. If it equals `1`, it sign-extends byte payload values from offset `2` into destination halfwords. For every other tag value, it reads halfwords from offset `2`. Both branches append a zero halfword and return the number of output halfwords including that terminator. It does not explicitly reject tags other than `1` or `2`.
- `func_020C440C` and `func_020C44A0` copy the 16-byte object as two bytes plus 14 bytes.
- The helper beginning at `0x020C4534` (listed as `func_020C4535_unk` in the disassembly; its loop body is labeled `func_020C4538`) checks bytes `0..1` and halfwords at offsets `2,4,6,8,10,12,14`. It returns `1` only if all 16 bytes are zero, otherwise `0`.

The operation-6 output is not passed to `func_020C44BC`, and `func_020C4564` does not call either constructor. Instead, it places raw transferred bytes on the stack and passes them to `func_020C46F0`. The first output byte therefore participates in the `"SEGASEGA"` comparison; there is no evidence it acts as the tag in this operation-6 path.

The all-zero helper is called from `func_020BDE3C` while examining 16-byte entries; an all-zero return takes a branch into further handling. This supports a zero-record/sentinel check in that caller, but the broader semantic label “absence” remains an inference. The constructors and converter are used elsewhere (for example, `func_020C4464` is called from `func_020997EC`); those call paths are separate from `func_020C4564`.

## 4. Operation-6 caller comparison

| Caller/path | Requested bytes | Descriptor source `+0x0C` / setup input | Staging destination | Final destination and handling |
|---|---:|---|---|---|
| Initialization via `func_0205616C`, called by `func_020C4564` | 1 | `0` | `0x02116CA0` | Byte is not read by `func_0205616C`; it establishes a separate request before the 16-byte request. |
| `func_020C4564 -> func_020C4BD0` | `0x10` | `0` | `0x02116CA0` | `func_020C4564` stack `sp+4`; consumed by `func_020C46F0` as described above. |
| `func_020C486C -> func_020C4D24 -> func_020C4BD0` | 8 | Pointer returned by `func_020C4E60` for the selected table entry | `0x02116CA0` | Object `+0x3C`; on success `func_020C486C` advances its cursor by 8 and subtracts 8 from remaining length. |
| `func_020C49E0` (after the 8-byte `func_020C486C` subrequest) | Runtime count: the returned count shifted right by context field `+0x45C` | Pointer returned by `func_020C4E60` through the subrequest output | `0x02116CA0` for each type-0 chunk | Caller-provided destination. On success, `func_020C4F44` transforms the destination bytes in place using an XOR/rolling-byte operation, then `func_020C4EE4` calls `func_0205FCC4` on them. No semantic name for the payload is established. |

These callers all dispatch through ARM7 operation 6, which selects the same callback literal and reads from `0x040001A2`. The differing descriptor source values are setup inputs, not the payload source used by the callback. Static code therefore supports a shared register-level read mechanism, but not that requests return the same logical record or same values.

## 5. Final assessment

1. **Where do the 16 bytes originate?** From the low byte of 16 halfword reads at `0x040001A2`, one per callback invocation, when the normal payload path runs. **CONFIRMED.**
2. **Hardware or ARM7 software?** ARM7 performs the MMIO writes, polls, reads, and destination stores. The payload values are sampled from a memory-mapped register, not generated by an ARM7 RAM copy or the descriptor source pointer. A hardware/peripheral producer is **STRONGLY SUPPORTED**; its physical identity and behavior are unknown.
3. **What does each byte represent?** Structurally, byte `i` is the low eight bits of the `i`th callback halfword sample. In this consumer, bytes `0..7` are compared to `"SEGASEGA"`, bytes `8..11` are compared as one word to caller context `+4`, and bytes `12..15` are unused. The underlying data meanings are **UNKNOWN**.
4. **Is it the tag-1/tag-2 structure?** No such connection is present in the traced path. The operation-6 buffer is raw stack data passed to `func_020C46F0`; the tag helpers construct/convert a different representation. **CONFIRMED no direct data-flow edge in this path; broader aliasing is not claimed.**
5. **What do tags 1 and 2 mean?** Directly, tag `1` selects byte-to-halfword conversion; the constructor tagged `2` populates halfwords, and the converter's non-1 branch reads halfwords. This is a byte-versus-halfword representation discriminator. Any higher-level semantic meaning is **UNKNOWN**.
6. **Where does the data go after `func_020C4564`?** The stack bytes are read by `func_020C46F0` and then discarded; only its return value influences subsequent branching and context state. No persistent copy of this 16-byte result is evidenced in this path. **CONFIRMED.**
7. **Do 8-byte and dynamic requests use the same source?** They use the same ARM7 callback and `0x040001A2` read endpoint. Their descriptor `+0x0C` setup inputs and ARM9 destinations differ. Equivalence of logical data is **UNKNOWN**.
8. **Strongest static conclusion:** operation 6 is a request-driven, polled byte sampler from a memory-mapped interface; ARM9 stages the low-byte samples and the 16-byte caller compares only the first 12 bytes, not interpreting them through the tag format.
9. **What requires runtime/hardware evidence?** The peripheral's identity/protocol; sampled values; poll completion and readiness state; whether the 16-byte path normally writes 16 fresh bytes; and the semantic purpose of the returned values.

No ROM, extracted binary, YAML, baseline disassembly, or prior experiment output was modified. New outputs are limited to the four files in this directory.
