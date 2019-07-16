Based on [Nintendo e-Reader Z80 API List](http://users.skynet.be/firefly/gba/e-reader/api_z80.htm), last updated on 2004-05-16.

| RST | Number | Function                                 |
| ----|--------| -----------------------------------------|
| 0   | 0x00   | [ERAPI_FadeIn](ERAPI_FadeIn)             |
| 0   | 0x01   | ERAPI_FadeOut                            |

## ERAPI_FadeIn 
Input:
* A: speed, number of frames (0..x)
Output: N/A