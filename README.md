# Fujifilm GFX-50S — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm GFX-50S** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `GXUP0001.DAT` (v4.82, 53.54 MB)
- **SHA-256**: `6bbc740ec4c6fe410a24a2bba48fe5b1736cc221beb76827b838243b06cfa515`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xb51000` | `0xd12c60` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x46025c.bin` | `0x46025c` | 32-bit | `0x1428000` | `0x142ecb0` | 1 | `decompiled/stream_01_0x46025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info GXUP0001.DAT
node open-camera-firmware.mjs unpack GXUP0001.DAT unpacked/
```
