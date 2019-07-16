Based on [Nintendo e-Reader Z80 API List](http://users.skynet.be/firefly/gba/e-reader/api_z80.htm), last updated on 2004-05-16.

| Opcode | Instruction | Function |
| ----|--------| ---------|
| `c7 00`| `rst 0x00 0x00`| [`ERAPI_FadeIn`](#erapi_fadein)|
| `c7 01`| `rst 0x00 0x01` | [`ERAPI_FadeOut`](#erapi_fadeout)|

## `ERAPI_FadeIn`

Inputs:
* `a`: speed, number of frames (0..x)

## `ERAPI_FadeOut`

Inputs:
* `a`: speed, number of frames (0..x)