# ARM7 Operations 7, 8 and 9

## Executive summary

**CONFIRMED:** The ARM7 worker dispatcher has direct branches for operation 7
to `0x0238AE10`, operation 8 to `0x0238AD58`, and operation 9 to
`0x0238AEC8`. These targets are confirmed by raw instructions at
`0x0238B5D0–0x0238B604` and by the ARM7 disassembly.

**CONFIRMED:** Operations 7 and 8 are chunked AUXSPI transfer handlers. Both
preserve an offset and byte count, split large requests by an alignment/page
size from state `+0x24` or `+0x20`, call the setup formatter, call
`0x0238AA48`, and advance the source/destination and offset across chunks.
Operation 7 is configured with formatter selector `2`; operation 8 with
selector `0xA`.

**CONFIRMED:** The ARM9 wrapper `func_020C4C78` submits operation 7 if
`func_02056144` returns 2 and operation 8 if it returns 1. `func_02056144`
loads `data_02116B80 + 4`, and so the selector is the state field at
`0x02116B84`, not a response byte or template byte.

**CONFIRMED:** The 16-byte template is not modified by
`func_020C4B0C`: local bytes `0..7` are `SEGASEGA`, `+8` is context `+4`,
and `+12..+15` are zeros. It calls `func_020C4C78` with size `0x10`.

**CONFIRMED:** `func_020C4C78` submits operation 7 or 8 through
`func_0205605C`, with transfer type `2`, event/request argument `0xA`, and
clears context `+0x24` before submission. It does not stage a 16-byte copy
back to a local ARM9 result buffer.

**POSSIBLE:** Operations 7 and 8 are send or verify/write-style AUXSPI
transactions. The instruction evidence proves data format and transfer
mechanics, but does not prove persistent storage semantics or a read/write
classification.

**UNKNOWN:** Operation 9's callback literal, the exact ARM7 callback mapping
for operations 7 and 8, whether any payload bytes are compared, stored, or
received, and whether ARM9's completed result persists to a save medium.

## Operation comparison

| Operation | Handler | Readiness | Chunk size | Formatter/selector | Payload callback | State/status |
|---|---|---|---|---|---|---|
| 7 | `0x0238AE10` | `0x0238AA0C` | `[state+0x24]` | `r1=0xA` | Literal at `0x0238AEBC`: `0x03800F80` | State `+0x30/+0x34` is passed to `0x0238A914` after each chunk |
| 8 | `0x0238AD58` | `0x0238AA0C` | `[state+0x24]` | `r1=2` | Literal at `0x0238AE0C`: `0x03802924` | State `+0x2C` is passed to `0x0238A914` after each chunk |
| 9 | `0x0238AEC8` | `0x0238AA0C` | No chunk loop | `r1=3` | Literal at `0x0238AF54`: `0x03802974` | Sets state `+0x10=1`; may set state `+0x00=1` |

The table's "payload callback" values are raw literal values from the ARM7
binary. It is not established that those DTCM-address values are direct code
addresses. The disassembler also identifies indirect callback mechanisms,
and previously validated direct callbacks include `0x0238AACC`,
`0x0238AB0C`, and `0x0238AB5C`.

## ARM9 selection

`func_020C56144`, runtime `0x02056144`, reads:

```text
ldr r0, .L_02056154
ldr r0, [r0]
ldr r0, [r0, #4]
bx lr
.L_02056154: .word data_02116b80
```

Evidence: baseline disassembly lines `139923–139931` and function symbol
`func_02056144` size `0x14`.

`func_020C4C78` at `0x020C4C78` does:

1. Clear context `+0x24`.
2. Call `func_02055AEC`.
3. Call `func_02056144`.
4. If value 2, construct a transfer descriptor with operation `7`,
   request argument `0xA`, and transfer type `2`.
5. Otherwise, call `func_02056144` again. If value 1, construct operation
   `8`, request argument `0xA`, and transfer type `2`.
6. On other values, submit neither operation.
7. On descriptor failure, copy `func_02055A64` into context `+0x24`.
8. Call `func_02055AFC` and return the request result.

The two descriptor blocks are direct instructions at
`0x020C4CAA–0x020C4CC2` for operation 7 and
`0x020C4CEA–0x020C4D02` for operation 8.

## Template path

The startup template path is:

`func_020C50AC -> func_020C4AF4 -> func_020C4B0C -> func_020C4C78`

At `0x020C50AC`, the template call is specifically reachable when:

- context `+0x24 == 1`;
- context `+0x34 != 0`;
- context `+0x2C == 0`.

It calls `func_020C4AF4` at `0x020C5120`.

`func_020C4AF4` only calls `func_020C4B0C` if global
`data_021222B8` is nonzero.

`func_020C4B0C`:

- requires `func_020C4B4C` to return nonzero;
- clears 16 bytes;
- copies 8 bytes from `data_020F574C`;
- stores context `[r4+4]` at local `sp+8`;
- calls `func_020C4C78(context, context+4? source, local buffer, 0x10)`.

The startup context supplies `0x1E`, but `func_020C4B0C` copies whatever value
is at context `+4`; it is not hard-coded to `0x1E` at this function. Other
callers of `func_020C4C78`, including `func_020C4A80`, `func_020C4D58`,
`func_020C4F8C`, and `func_020C4FD4`, use other source pointers/counts. The
signature template is one caller, not the only caller.

## Persistent-storage conclusion

No direct call chain in the reconstructed ARM9 code identifies operations 7
or 8 as save/load primitives. They consume a generic transfer-manager
descriptor and AUXSPI handlers. There are nearby context callbacks and
configuration fields, but no static instruction proves that their completion
sets a file-system state or writes cartridge save media.

Confidence:

- Operation behavior and selection: CONFIRMED.
- AUXSPI mechanism: CONFIRMED at instruction level; peripheral semantics are
  outside the binary.
- Persistent storage relationship: UNKNOWN.
- Operation 7/8 read-versus-write direction: POSSIBLE only.

