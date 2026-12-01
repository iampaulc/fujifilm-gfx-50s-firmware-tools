# fujifilm-gfx-50s-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm GFX-50S** (`GXUP0001.DAT`, v4.82).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **GFX-50S** |
| **Processor** | Unknown |
| **Firmware File** | `GXUP0001.DAT` (v4.82, 53.54 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `6bbc740ec4c6fe410a24a2bba48fe5b1736cc221beb76827b838243b06cfa515` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xb51000` | `0xd12c60` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x46025c.bin` | `0x46025c` | 32-bit | `0x1428000` | `0x142ecb0` | 1 | `decompiled/stream_01_0x46025c.c.gz` |

## Usage

Inspect or unpack your own official `GXUP0001.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info GXUP0001.DAT
node open-camera-firmware.mjs unpack GXUP0001.DAT unpacked/
```
