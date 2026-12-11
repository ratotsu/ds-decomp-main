# SEGASEGA provenance and SPI transaction investigation

## Executive summary

**CONFIRMED:** In the JP ARM9 image, the eight bytes `53 45 47 41 53 45 47 41`
are a separate, four-byte-aligned data object at file offset `0xF574C` and
runtime address `0x020F574C`. The disassembly labels it `data_020F574C` and
emits it as `.byte`, not as instructions. The startup comparison loads its
address through a PC-relative literal pool and compares exactly eight bytes.
There is a second reference to the same data object: `func_020C4B0C` copies the
eight bytes into a 16-byte template.

**CONFIRMED:** The USA ARM9 image contains the equivalent bytes at file offset
`0xF5C44`, runtime address `0x020F5C44`. Raw Thumb code and two pointer literals
show the corresponding comparison and template-construction uses. No exact
signature sequence was found in any other extracted `.bin` among the 106 JP
files or 106 USA files, including overlays.

**STRONGLY SUPPORTED:** The signature is a software-level record-format marker,
not a proven manufacturer or hardware identifier. The startup check compares
response bytes `0..7` against the marker and response word `+8` against a
caller-supplied constant `0x1E`. Separately, `func_020C4B0C` constructs a
16-byte template with the same prefix, the same context word at `+8`, and zero
bytes at `+12..+15`, then submits it through an operation-7/8 request path.
That reuse supports a record-format interpretation but does not establish what
the record represents.

**CONFIRMED, with one unresolved parameter:** ARM7 operation 6 sends setup
bytes through `0x040001A2`, then clocks the requested response bytes by writing
zero to `0x040001A2` and sampling its low byte. The operation-6 setup input is
zero and the formatter selector is 3. If its mode field is 1, 2, or 3, the
outgoing setup bytes are respectively `03 00`, `03 00 00`, or `03 00 00 00`.
The code path inspected does not establish the mode's runtime value, so the
actual number of setup bytes is unresolved. The 16-byte request adds sixteen
zero dummy writes and samples sixteen response bytes, if readiness and every
poll complete.

**UNKNOWN:** Static evidence does not identify a particular device, save
medium, authentication scheme, or intended interpretation of `0x1E`. The
strongest result is a startup-time validation of a record-like SPI response,
followed by conditional callback processing. A later path reuses the same
format in an operation-7/8 payload, but its semantic purpose is not named in
the binary.

## Findings and confidence

| Finding | Confidence |
|---|---|
| JP signature object, address, byte alignment, and PC-relative references | CONFIRMED |
| USA equivalent signature and equivalent raw Thumb comparison | CONFIRMED |
| `0x1E` is a caller constant, not response-derived | CONFIRMED |
| ARM7 samples response bytes from the `0x040001A2` register path | CONFIRMED from instructions; peripheral attribution is documentation-supported |
| Combined setup and 16-byte payload form one held-select operation-6 sequence | STRONGLY SUPPORTED by code plus register documentation |
| The bytes identify a record format or record class | STRONGLY SUPPORTED |
| The record is a save-device identifier, compatibility key, or authentication value | POSSIBLE only; not established |
| Runtime setup mode, physical device, actual response bytes, and later gameplay/save effect | UNKNOWN |

## Transaction in one view

```text
ARM9 func_020C4564
  -> one-byte preflight: func_0205616C
     -> operation 2, one unit
     -> operation 6: setup source 0, count 1, result at manager+0x120
  -> operation 6: setup source 0, destination sp+4, count 16
ARM7 worker 0x0238B4A0
  -> dispatch operation 6 at 0x0238B570 / 0x0238B5C8
  -> handler 0x0238ACEC
     -> readiness 0x0238AA0C
     -> formatter 0x0238ABF4, selector 3, setup callback 0x0238AB0C
     -> transfer helper 0x0238AA48, response callback 0x0238AACC
        -> sixteen A2 zero writes / halfword reads / byte stores
  -> normal completion event path 0x0238B660-0x0238B67C
ARM9 copies the staging result and checks it in func_020C46F0
```

The one-byte preflight is a separate ARM9 request and not part of the later
16-byte response. It is preceded by its own operation-2 request. The code
proves that the preflight sends the same zero setup input and requests one
sample; it does not prove what the peripheral does with that transaction.

## Startup decision and consequences

The JP call chain is `func_0200C95C` --BL at `0x0200CA6A-->`
`func_02086EC0` --BL at `0x02086EFA-->` `func_020C47C0` --BL at
`0x020C47F4-->` `func_020C4564`. The comparison is called by
`func_020C4564` at `0x020C469C`.

`func_020C46F0` returns 1 for a prefix mismatch, 2 for a word mismatch, and
after both matches returns 1 or 0 according to `func_020C5E70(0x320)`. The
immediate caller treats results 1 and 2 alike: both skip
`func_020C5BDC(0x320)`. Result 0 calls that function and stores its boolean
result at context `+0x30`. Every comparison outcome calls
`func_020C5CB8(0x320)` and updates context `+0x45C`. These functions walk
registered callback lists; the code does not assign semantic names to the
individual callback actions.

The startup context is stored through global `data_021222B8`, so it survives
the immediate call. `func_020C46F0` itself does not store a "device ID" or a
comparison result. The branch affects callback processing and context state:
the `+0x30` callback result is only written on the all-match path, and the
`+0x45C` field is updated in either branch. The mismatch branch does not set
the transfer error field or abort `func_020C4564`.

The signature check is not repeated by a second direct call to
`func_020C46F0` in the JP baseline or USA raw ARM9 scan. The second use of the
signature is a distinct, conditionally reached template-construction path:
`func_020C50AC` can call `func_020C4AF4`, which calls `func_020C4B0C`.
That routine builds the 16-byte template and submits it through
`func_020C4C78` as operation 7 or 8, depending on transfer-manager state. This
is evidence of a shared record layout, not proof of save semantics or of a
second signature test.

## Hardware-documentation boundary

GBATEK, "DS Cartridge I/O Ports"
([problemkaputt.de/gbatek.htm](https://problemkaputt.de/gbatek.htm)), documents:

- `0x040001A0` as AUXSPICNT; bit 6 holds chip select, bit 7 is busy, bit 13
  selects serial/SPI mode, and bit 15 enables the slot.
- `0x040001A2` as AUXSPIDATA; a write starts a transfer, sends the low data
  byte, and receives data simultaneously.
- `0x040001A4` as ROMCTRL; it is a separate gamecard-bus control register.

The game binary independently proves the addresses, access widths, values,
masks, and branches. The register names and hardware meanings above come from
GBATEK, not from guessed symbols. GBATEK's description of bit 6 is consistent
with the code holding selection through setup and payload and clearing it
before the final transfer unit. It still cannot identify the device that
returned the bytes.

## Important unresolved questions

1. What runtime value is read from the ARM7 state field at `+0x28`, and hence
   whether setup length is two, three, or four bytes?
2. Which physical cartridge/peripheral is connected to the SPI path, and what
   response bytes does it return?
3. Does `SEGASEGA` distinguish a record format, a device class, or another
   higher-level condition?
4. What do operations 7 and 8 do semantically with the generated 16-byte
   template?
5. Does callback selection alter later save behavior or gameplay? The direct
   startup path does not prove that connection.

## Scope and outputs

Static inspection only. No ROM, extracted binary, YAML, baseline disassembly,
or prior experiment output was modified. The five new reports are:

- `REPORT.md`
- `spi_transaction.txt`
- `signature_provenance.txt`
- `startup_control_flow.txt`
- `evidence_and_hypotheses.txt`

