# Panasonic Lumix DMC-VLUX20 - Reverse Engineering & Modding Blueprint

- **Firmware**: `VL20_V20.bin` (v2.00, 10814976 bytes)
- **MD5**: `066a6544a4d15102a197db57dfa5f3bc` (verified)
- **SHA-256**: `92e96cb92f310994d7468b7f5f82ddad164fc3d538df3c8135ddeceafb16441d`
- **SDRAM VMA**: `0x77880000`
- **Ghidra 12.2 C**: **9,998 functions** (99.98% clean, 412,528 lines, 9.96 MB)

## Partitions (14)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x558000` (5472 KB) | `0x00010000` |
| `02` | `storage` | `0x55c600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x55c600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x55e600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x560600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x563600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x568600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x578600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x5a0600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x7e0600` | `0x200000` (2048 KB) | `0x00888000` |
| `11` | `ninsho_fc1` | `0x9e0600` | `0x4000` (16 KB) | `0x011b4000` |
| `12` | `ninsho_fc2` | `0x9e4600` | `0x1c000` (112 KB) | `0x011b8000` |
| `13` | `frame_pack` | `0xa00600` | `0x50000` (320 KB) | `0x011d4000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: VL20 v2.00 ===
Partitions: 14
Program VMA (detected): 0x77880000
Free Code Cave (0xFF) : 0x521f2c..0x557fff (216.2 KB)
  DMC-          -> 0x2b1d30:"DMC-GF1"
  .upd          -> 0x2ed845:"A:\\VL20e.upd", 0x2ed851:"A:\\VL20.upd"
  .AHX          -> 0x2ed85b:"\\VL20.AHX", 0x2ed866:"\\VL20E.AHX"
  FIRMWARE.BIN  -> 0x2c21b9:"B:\\FIRMWARE.BIN", 0x2c21c9:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x2c219b:"wB:\\ROMDATA.BIN", 0x2c21aa:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x295453:"wB:\\SETUP.ADJ", 0x295461:"A:\\SETUP.ADJ"
  .RAW          -> 0x2c6f1c:".RAW", 0x2ed962:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xf7cdc
```
