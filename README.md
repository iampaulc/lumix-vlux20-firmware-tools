# Panasonic Lumix DMC-VLUX20 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (9,998 functions / 412,528 lines of C)** for the **Panasonic Lumix DMC-VLUX20** (v2.00, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `066a6544a4d15102a197db57dfa5f3bc`.
  - SHA-256: `92e96cb92f310994d7468b7f5f82ddad164fc3d538df3c8135ddeceafb16441d`.
- **Full C Decompilation Included (`decompiled/vlux20_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x77880000`** (`mn10300:LE:32:default`).
  - **9,998 functions** decompiled (**99.98% clean**, **412,528 lines of C**, ~9.96 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/vlux20_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77880000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `VL20_V20.bin` | Official v2.00 firmware image |
| `VLUX20_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin vlux20_program.elf auto
```
