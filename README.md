# Nikon D300S — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (9286 functions)** for the **Nikon D300S** (`D300S102.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D300S102.bin` (7.50 MB)
- **SHA-256**: `2a59dbce23fb89717f476a79346a08d074232ea69584d7e1b69730bd5cdb61a2`
- **Modules**: `a810_010200.bin`, `b810_102_.bin`
- **Ghidra 12.2 Decompilation**: **9286 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (1 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D300S102.bin
node open-camera-firmware.mjs unpack D300S102.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D300S102_mod.bin --brand nikon
```
