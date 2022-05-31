| Card              | IF  | CMPSV | S-V | YPbPr | YUV | Tuner | BPw | RGB | V4L |
|-------------------|-----|-------|-----|-----------|-----|-------|-----|-----|-----|
| [[WinTV-HVR-1950]]| USB | Y     | Y   | N         | N   | Y     | N   | |
| [[GVUSB-2]]       | USB |Y     | Y   | N         | Y   | N     | Y   |     | N   |
| [[Ezcap 170]]     | USB |Y     | Y   | N         | Y   | N     | Y   | | N | 
| [[PA3518U-1TV]]   | USB |Y     | Y   | N         | Y   |       |     | | 
| [[UB445-U2]]      | USB |      |     |           |     |       |     | |
| [[ViewCast 260e]] | PCIe| Y     | Y   | Y         |     |       |     | |  Y |
| [[AJA Kona LHe]]  | PCIe|      |     |           |     |       |     | | N |
| [[AJA Kona LHi]]  | PCIe|      |     |           |     |       |     | | N|
| [[Hauppauge USB-Live 2]] | USB | Y | Y | N | Y | N | Y | N | Y |

## key
 - inputs:
   - CMPSV: composite video (yellow rca)
   - S-V: s-video (4-pin din, Y/C, luma/chroma, seperated-video)
   - YPbPr: composite video
 - YUV: captures in raw YUV
 - Tuner: includes a cable/ota tuner of some sort (and antenna hookup)
 - BPw: bus powered. If `N`, an external power supply is required.
 - RGB: captures in raw RGB
 - V4L: has existing v4l drivers