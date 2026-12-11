# SEGASEGA signature and operation-6 protocol investigation

## Executive conclusion

**CONFIRMED — signature control flow.** The only direct ARM9 call to
`func_020C46F0` in the baseline is from `func_020C4564`, at BL instruction
`0x020C469C`. The function compares response bytes `0..7` with the eight bytes
at `0x020F574C` (`53 45 47 41 53 45 47 41`), then compares the little-endian
word at response `+8` with context `+4`. The context value is set to `0x1E` by
the sole caller chain. Bytes `12..15` are not examined.

**STRONGLY SUPPORTED — initialization-time probe.** The caller chain is reached
from `func_02086EC0`, called by the ARM9 initialization routine
`func_0200C95C`. It performs operation 6 over the ARM7 gamecard SPI interface,
then gates subsequent callback processing based on the comparison result. This
is consistent with checking a peripheral response or stored format, but the
binary does not label the purpose as device detection, compatibility checking,
authentication, save identification, or any other semantic category.

**CONFIRMED — protocol-level software behavior.** ARM7 operation 6 sends setup
bytes through `0x040001A2`, then clocks response bytes by writing zero to that
register and stores the low byte of each returned halfword. Its transfer helper
uses `0x040001A0` values `0xA040` and `0xA000`, polling bit `0x80`. The setup
call for the 16-byte request uses source value zero and selector value 3. For
supported global setup modes 1, 2, or 3, this forms bytes beginning with `03`
followed by zero byte(s); the byte count is 2, 3, or 4 respectively. The global
mode was not established here, so the exact setup length is unresolved.

**External hardware documentation** identifies `0x040001A0` as AUXSPICNT,
`0x040001A2` as AUXSPIDATA, and `0x040001A4` as ROMCTRL/gamecard bus control.
It describes AUXSPICNT bit 7 as busy, bit 6 as hold chip select, bit 13 as
serial/SPI mode, bit 15 as slot enable, and AUXSPIDATA writes as starting a
transfer while receiving data simultaneously. This matches the observed
software sequence. The documented address map does not, by itself, identify
what cartridge/device returned `"SEGASEGA"` or what that signature means.

**Strongest interpretation:** this is a startup-time read/probe over the
gamecard serial interface, with a response prefix and a checked 32-bit field.
If the global setup mode is 3, the setup sequence `03 00 00 00` is consistent
with a serial read command plus a zero address. Calling it a save-chip read or
device-identification protocol remains an inference, not a ROM-proven fact.

## 1. `func_020C46F0` and its caller

### Mode-aware function behavior

`func_020C46F0` is Thumb code at `0x020C46F0–0x020C4727`.

| Address | Instruction/effect | Evidence |
|---|---|---|
| `0x020C46F0` | `push {r3,r4,r5,lr}` | Thumb function entry |
| `0x020C46F2` | `mov r5,r0` — retain context pointer | Context is argument 0 |
| `0x020C46F4` | Load pointer to `data_020F574C` | Literal at `0x020C4728` |
| `0x020C46F6` | `mov r2,#8` | Comparison length is 8 |
| `0x020C46F8` | `mov r4,r1` — retain response pointer | Response is argument 1 |
| `0x020C46FA` | `blx func_02003F38` | Arguments: literal, response, 8 |
| `0x020C46FE–0x020C4700` | If comparator result is nonzero, return `1` | Mismatch path |
| `0x020C4706–0x020C4708` | Load context `[r5+4]` and response `[r4+8]` | Second comparison |
| `0x020C470A` | `cmp r1,r0` | 32-bit word compare |
| `0x020C470E–0x020C4710` | If unequal, return `2` | Context-word mismatch |
| `0x020C4712–0x020C4716` | Call `func_020C5E70(0x320)` | Callback/predicate walk |
| `0x020C471A–0x020C4724` | Return `1` if that call is nonzero, else `0` | Final result |

`func_02003F38` at `0x02003F38` compares `r2` bytes, returns zero on equality,
and returns a nonzero byte difference on mismatch. The literal at
`0x020F574C` is exactly `53 45 47 41 53 45 47 41`. In this caller path:

| Response bytes | Observed use |
|---|---|
| `+0..+7` | Compared byte-for-byte with `SEGASEGA` |
| `+8..+11` | Loaded as one 32-bit word and compared with context `+4` |
| `+12..+15` | Not read by `func_020C46F0` or its caller’s subsequent handling |

The function does not validate the final four response bytes, and the 32-bit
load is not itself a protocol parser; it is a direct equality check.

### Direct caller inventory

The complete ARM9 baseline search found one direct `BL func_020C46F0`:

```
func_020C4564:
  0x020C4694  mov r0,#1
  0x020C4696  str r0,[r5,#0x2C]
  0x020C4698  mov r0,r5
  0x020C469A  add r1,sp,#4
  0x020C469C  bl func_020C46F0
```

`func_020C4564` reaches this point only after its one-byte setup request and
16-byte operation-6 request report success. The response is the local
`sp+4` buffer. No other direct caller or alternate literal representation of
the signature was found in the complete baseline disassembly or its associated
baseline analysis files.

## 2. Context origin and response comparison value

The caller chain is:

```
func_0200C95C (ARM9 initialization sequence)
  -> func_02086EC0
     -> func_020C47C0
        -> allocate 0x460-byte object with func_020BA71C
        -> func_020C4564
           -> func_020C46F0
```

Evidence:

1. `func_0200C95C` calls `func_02086EC0` in its initialization sequence.
2. `func_02086EC0` loads `r0=0x1E`, `r1=0x1001`, `r2=data_020F3FE4`, and
   `r3=[data_020F3FE0]=0x0A`; it passes stack arguments `0x10000` and
   `func_02087710` to `func_020C47C0` (`0x02086EC0` code and literals at
   `0x02086F04–0x02086F1C`).
3. `func_020C47C0` returns early if global `data_021222B8` is nonzero.
   Otherwise it requests `0x46 << 4 = 0x460` bytes from `func_020BA71C`.
4. On allocation success, `func_020C47C0` passes the allocation as argument 0
   and its original argument 0 (`0x1E`) as argument 1 to `func_020C4564`.
5. At `0x020C4570`, `func_020C4564` stores argument 1 at context `+4`.
   Therefore the comparison value is exactly `0x0000001E`; it is caller-supplied,
   not derived from the response.
6. `func_020C4564` initializes other context fields, including mode `0x1001`
   at `+0x14`, callback pointer `func_02087710` at `+0x1C`, a zeroed status /
   callback area, and a table pointer at `+0x34`. The object is registered
   globally through `data_021222B8`.

The callback at `func_02087710` updates `data_020FFE84` in selected status
cases and can call `func_0200D144` / `func_0200D37C`. That does not assign a
semantic meaning to the hardware response or the signature.

## 3. Signature purpose: what is and is not established

**CONFIRMED:** this check runs in an ARM9 initialization path, requests data
from operation 6, compares a fixed eight-byte prefix, and then compares a
32-bit response field against `0x1E`.

**STRONGLY SUPPORTED:** it acts as a protocol/response gate for a gamecard SPI
transaction. The response is obtained by a serial-transfer routine and the
result affects which callback list is invoked.

**INFERRED:** because the gamecard SPI interface is commonly used for cartridge
backup storage, and the operation-6 setup for the zero-source request resembles
a command plus address bytes, this could be a stored-format or compatibility
probe. The code does not establish that it checks a save chip, identifies a
particular device, authenticates hardware, or gates save access.

The words `"SEGASEGA"` are literal bytes, not a proven product name. No other
match or alternate encoding was found in the ARM9 baseline. The word at `+8`
is compared with a fixed caller value of `30`; no code in this chain documents
it as a version, model, key, or identifier.

The checked fields do not establish a complete response format: only bytes
`0..7` and `8..11` are validated, bytes `12..15` are ignored, and there is no
length field, checksum, tag, or interpretation of those last four bytes in
this path.

## 4. Comparison with other operation-6 requests

The separate one-byte request in `func_0205616C` uses setup input zero and is a
prerequisite to this initialization probe; its sampled byte is not consumed by
that helper. The 16-byte request also uses setup input zero and sends its
response to `func_020C4564`'s stack buffer.

Other callers use the same operation-6 handler and AUXSPIDATA callback, but
different request arguments:

- The fixed 8-byte path through `func_020C486C -> func_020C4D24 ->
  func_020C4BD0` uses the selected table-entry value returned by
  `func_020C4E60` as the setup input and copies the response to object `+0x3C`.
- The dynamic path in `func_020C49E0` uses the corresponding selected
  setup-input value, requests a runtime-derived count, then transforms the
  response in place and passes it to `func_0205FCC4`.

The setup formatter uses descriptor `+0x0C` to form the bytes sent before the
sampled response. Thus, the 8-byte and dynamic requests can issue different
setup/address values from the zero-input 16-byte probe even though they use the
same A0/A2 register path. Static evidence establishes a shared physical
interface, not identical logical records, addresses, or meanings.

## 5. Failure and control behavior

`func_020C46F0` result and caller behavior:

| Condition | `func_020C46F0` return | `func_020C4564` path |
|---|---:|---|
| First 8 bytes differ | `1` | Branches to `0x020C46BC`; skips `func_020C5BDC(0x320)` |
| First 8 match, response word differs from `0x1E` | `2` | Same branch to `0x020C46BC`; skips `func_020C5BDC(0x320)` |
| Both match and `func_020C5E70(0x320)` is nonzero | `1` | Same branch to `0x020C46BC` |
| Both match and that call is zero | `0` | Calls `func_020C5BDC(0x320)` and stores its boolean result at context `+0x30` |

All four cases then reach `func_020C5CB8(0x320)` and update context `+0x45C`.
Thus a signature mismatch does **not** return an error from
`func_020C4564`, set its status field to an error, or stop that function. It
selects a different callback-processing branch. There is no explicit fallback
hardware transaction in this compare-failure branch.

Transport failures are distinct:

- `func_020C4564` sets context status `+8` to `3` when the one-byte or 16-byte
  transfer request fails, obtains an error value via `func_02055A64`, and may
  call the supplied callback.
- ARM7 worker permission failure sets descriptor status to `3`.
- ARM7 operation 6 returns early if readiness helper `0x0238AA0C` returns zero.
  The worker had cleared status before dispatch, so this path can still reach
  common completion with zero status and ARM9 may copy unchanged staging bytes.
- Poll loops at `0x0238AA80` and `0x0238AADC` have no visible timeout. A blocked
  poll prevents normal completion; earlier byte stores are not rolled back.

The stale-buffer caveat means the comparison’s input is not guaranteed to be a
fresh 16-byte response on every status-zero completion.

## 6. Effect on initialization, gameplay, and save access

The only traced caller is reached during `func_0200C95C` initialization via
`func_02086EC0`. This supports calling the check initialization-time. The code
directly proves only that its return influences callback processing and context
state. The inspected path contains no direct gameplay action or explicit
save-read/write call. Whether later systems use the resulting context to enable
save access or peripheral support is **UNKNOWN**.

## 7. Evidence boundaries and strongest next step

Static evidence establishes:

- The signature bytes, comparison length, caller, expected word `0x1E`, and
  result branches.
- The gamecard SPI register sequence and the ARM7 command/data phases.
- That other ARM7 operation handlers also use the shared transfer/register
  helpers.

Static evidence does not establish:

- The runtime value of the global setup mode at `[0x03808F00]+0x28`.
- Whether this request usually produces 2, 3, or 4 setup bytes.
- The actual bytes returned by the cartridge/peripheral.
- Whether `SEGASEGA` identifies a specific product or save format.
- Whether the signature check is a compatibility check, save-chip probe,
  authentication step, or some other initialization condition.
- Whether the result affects later save/gameplay behavior outside the traced
  caller chain.

Most valuable next investigation: trace a real operation-6 transaction at
runtime, logging the global setup mode, writes to `0x040001A0/0x040001A2`, the
16 bytes at `0x02116CA0`, the descriptor status, and the subsequent callback
selection. This would establish actual command length, response contents, and
whether the signature path is taken; semantic purpose may still require game
callers or cartridge documentation.

## Sources

### Binary evidence

- ARM9 main baseline:
  `work/experiments/baseline-001/disassembly/_dsd_gap@main_0.s`
  (`func_0200C95C`, `func_02086EC0`, `func_020C4564`, `func_020C46F0`,
  `func_02003F38`, and the `data_020F574C` literal).
- ARM7 mode-aware disassembly:
  `work/experiments/arm7-mode0-investigation/disassembly/arm7_full_arm_mode.txt`.
- ARM7 validated register inventory:
  `work/experiments/arm7-operation6-validation/REPORT.md` and
  `work/experiments/arm7-operation6-independent-audit/register_accesses.txt`.
- Prior data-flow analysis:
  `work/experiments/operation6-data-origin/REPORT.md`.

### External hardware documentation (separate from ROM evidence)

- GBATEK, “DS Cartridge I/O Ports,”
  [https://problemkaputt.de/gbatek.htm](https://problemkaputt.de/gbatek.htm).
  Its register map lists `40001A0h` as AUXSPICNT, `40001A2h` as AUXSPIDATA,
  and `40001A4h` as gamecard bus ROMCTRL. Its AUXSPICNT description assigns
  bit 7 to busy, bit 6 to hold chip select, bit 13 to serial/SPI mode, and bit
  15 to slot enable. Its AUXSPIDATA description states that a write starts a
  transfer and receives data simultaneously, with data in bits 0–7.

These hardware labels and bit meanings come from GBATEK, not from the game
binary. The binary independently supplies the register addresses, access
widths, values, masks, and control flow.
