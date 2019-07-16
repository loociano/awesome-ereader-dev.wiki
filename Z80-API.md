The following API expands [Tim Schuerewegen's Nintendo e-Reader Z80 API List](http://users.skynet.be/firefly/gba/e-reader/api_z80.htm), which was last updated in 2004.

| Opcode | Instruction | Function |
| ----|--------| ---------|
| `c7 00`| `rst 0x00 .db 0x00`| [`ERAPI_FadeIn`](#erapi_fadein)|
| `c7 01`| `rst 0x00 .db 0x01`| [`ERAPI_FadeOut`](#erapi_fadeout)|
| `cf 00`| `rst 0x08 .db 0x00`| [`ERAPI_Exit`](#erapi_exit)|

## `ERAPI_FadeIn`

Inputs:
* `a`: speed from `0x00` to `0xff`, the smaller the fastest.

## `ERAPI_FadeOut`

Inputs: untested

## `ERAPI_Exit`

Finishes the program execution.

Inputs:
* `a`: `0x01` to restart program, `0x02` to return to the e-Reader BIOS.