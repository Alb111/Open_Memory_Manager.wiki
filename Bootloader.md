# Bootloader

The bootloader subsystem currently lives in `OMM/src/housekeeping`. It is not present in the current `OMM_CPU` top-level path.

## Purpose

The bootloader copies program data from an external SPI flash into the SRAM-backed memory controller before releasing the rest of the system. It allows the chip to start from external nonvolatile storage instead of requiring SRAM contents to be preloaded.

## OMM RTL Blocks

| Module | Purpose |
|---|---|
| `spi_engine.sv` | Low-level SPI master. Sends command/address bytes and receives flash data bytes. |
| `boot_fsm.sv` | Boot sequence controller. Sends read command `0x03`, sends the start address, collects bytes, packs 32-bit little-endian words, and writes them to memory. |
| `housekeeping_top.sv` | Integrates `spi_engine` and `boot_fsm` and exposes a memory-controller-facing interface. |
| `boot_flash_wrapper.sv` | Cocotb wrapper for bootloader plus Cypress flash model tests. |
| `boot_mem_wrapper.sv` | Cocotb integration wrapper for bootloader-to-memory tests. |

## External SPI Pins In OMM

| Function | Current pad |
|---|---|
| Flash `MISO` | `bidir[40]` |
| Flash `SCLK` | `bidir[1]` |
| Flash `MOSI` | `bidir[2]` |
| Flash `CSB` | `bidir[3]` |
| Debug/pass-through enable | `bidir[41]` |

## Boot Sequence

1. Reset is released while pass-through/debug mode is low.
2. The boot FSM drives SPI read command `0x03`.
3. It sends the 24-bit start address, currently parameterized from `SRAM_BASE_ADDR`.
4. It reads bytes from flash and packs four bytes into one 32-bit little-endian word.
5. It writes each word to the memory-controller interface using full word strobes.
6. After `BOOT_SIZE` bytes, `boot_done_o` and `cores_en_o` assert.

`housekeeping_top` defaults to `BOOT_SIZE = 512` bytes and `SRAM_BASE_ADDR = 0x0000_0000`.

## Pass-Through Mode

When `pass_thru_en_i` is asserted:

- Internal bootloader activity is suppressed.
- The boot memory path is not selected.
- External tooling can safely own the flash pins for programming or debug.

In `OMM/chip_core`, `debug_mode` selects the normal directory/memory path even before boot completes.

## Verification

Relevant `OMM` targets:

```bash
make test-boot
make test-boot-flash
make test-boot-mem
```

The current tests cover reset behavior, complete boot transfers, pass-through behavior, boot interruption, Cypress flash-model interaction, and boot writes reaching the SRAM-backed memory path.

## OMM_CPU Status

`OMM_CPU` currently has no SPI bootloader in its top-level RTL. Its PicoRV32 reset is held until local SRAM initialization finishes, then the CPU starts at address `0x0000_0000`. The repository does include tiny source-level RV32IM stress programs under `firmware/stress_tests`, but a complete hardware firmware load path is still open work for that repository.
