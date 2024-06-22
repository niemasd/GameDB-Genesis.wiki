# Memory Map

|   Start  |    End   | Label                     |
| :------: | :------: | :-------------------------|
| `0x0000` | `0x00FF` | 68000 Vectors             |
| `0x0100` | `0x010F` | System Type<sup>1</sup>   |
| `0x0110` | `0x0116` | Copyright (`"(C)SEGA"`)   |
| `0x0117` | `0x0117` | Space Character (`" "`)   |
| `0x0118` | `0x011F` | Release Date (`YYYY.MMM`) |
| `0x0120` | `0x014F` | Game Title (Domestic)     |
| `0x0150` | `0x017F` | Game Title (Overseas)     |
| `0x0180` | `0x018D` | Serial Number             |
| `0x018E` | `0x018F` | ROM Checksum              |
| `0x0190` | `0x019F` | Device Support            |
| `0x01A0` | `0x01A7` | ROM Address Range         |
| `0x01A8` | `0x01AF` | RAM Address Range         |
| `0x01B0` | `0x01BB` | Extra Memory              |
| `0x01BC` | `0x01C7` | Modem Support             |
| `0x01C8` | `0x01DF` | Space Characters (`" "`)  |
| `0x01F0` | `0x01F2` | Region Support            |
| `0x01F3` | `0x01FF` | Space Characters (`" "`)  |

<sup>1</sup>Disc ID is one of the following strings: `"SEGA MEGA DRIVE "`, `"SEGA GENESIS    "`, `"SEGA 32X        "`, `"SEGA EVERDRIVE  "`, `"SEGA SSF     
   "`, `"SEGA MEGAWIFI   "`, `"SEGA PICO       "`, `"SEGA TERA68K    "`, `"SEGA TERA286    "`

# Sources
* [Plutiedev](https://plutiedev.com/rom-header)