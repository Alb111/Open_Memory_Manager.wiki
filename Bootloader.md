# Bootloader
 
The bootloader subsystem lives in `OMM/src/housekeeping`. It is not present in the `OMM_CPU` top-level path.
 
## Purpose
 
The bootloader copies program data from an external SPI flash into the SRAM-backed memory controller before releasing the rest of the system. It allows the chip to start from external nonvolatile storage instead of requiring SRAM contents to be preloaded.
 
## OMM RTL Blocks
 
| Module | Purpose |
|---|---|
| `spi_engine.sv` | Low-level SPI master. Sends command and address bytes and receives flash data bytes. |
| `boot_fsm.sv` | Boot sequence controller. Sends read command `0x03`, sends the start address, collects bytes, packs 32-bit little-endian words, writes them to memory, and signals `boot_started_o` for the WhoAmI pulse. |
| `housekeeping_top.sv` | Integrates `spi_engine` and `boot_fsm`, exposes a memory-controller-facing interface, implements the startup clear window counter, and generates the `whoami_pulse_o` handshake signal for both directory interfaces. Accepts `whoami_ready_i` back from the directory interface tserializers to confirm the WhoAmI transmission was accepted. |
| `boot_flash_wrapper.sv` | Cocotb simulation wrapper connecting the bootloader to the Cypress S25FL128L vendor flash model. |
| `boot_mem_wrapper.sv` | Cocotb integration wrapper connecting the full chain from flash through the bootloader to the physical SRAM macros. |
| `chip_core_boot_wrapper.sv` | Cocotb simulation wrapper for chip-level pad routing tests. |
| `whoami_tb_wrapper.sv` | Cocotb simulation wrapper for WhoAmI handshake integration tests with the directory interfaces. |
 
All wrapper files are simulation-only and are not included in the LibreLane synthesis flow.
 
## External SPI Pins in OMM
 
| Function | Pad |
|---|---|
| Flash MISO | `input_in[0]` |
| Debug / pass-through enable | `input_in[1]` |
| Flash SCLK | `bidir[1]` |
| Flash MOSI | `bidir[2]` |
| Flash CSB | `bidir[3]` |
 
## Boot Sequence
 
1. Reset is released while pass-through/debug mode is low.
2. The boot FSM waits for a fixed startup window (`CLEAR_CYCLES`, default 4100 clock cycles) to allow the cache controller and directory controller to finish clearing their internal state before any program data is written to memory.
3. On the first cycle after the FSM becomes active, `whoami_pulse_o` is asserted and held until both directory interface serializers confirm receipt via `whoami_ready_i`. This triggers each directory interface to transmit its assigned CPU core ID over the interposer serial link before the cores are released.
4. The boot FSM pulls `flash_csb_o` low and sends SPI read command `0x03` followed by three address bytes pointing to `SRAM_BASE_ADDR`.
5. The SPI engine clocks in bytes from flash one bit at a time, sampling MISO on each rising SCK edge.
6. The boot FSM collects four bytes and packs them into a 32-bit little-endian word.
7. Each completed word is written to the memory controller interface with a one-cycle `mem_valid_o` pulse and full byte strobes (`mem_wstrb = 4'b1111`).
8. Steps 5–7 repeat until `BOOT_SIZE` bytes have been transferred.
9. `flash_csb_o` returns high, `boot_done_o` and `cores_en_o` assert and remain high, releasing the CPU cores to begin execution from address `0x0000_0000`.
`housekeeping_top` defaults to `BOOT_SIZE = 512` bytes and `SRAM_BASE_ADDR = 32'h0000_0000`.
 
## Pass-Through Mode
 
When `pass_thru_en_i` (mapped to `debug_mode` in `chip_core.sv`) is asserted:
 
- The boot FSM and SPI engine are both held in reset via `reset_ni && !pass_thru_en_i`.
- The SPI pad output enables (`bidir_oe` for SCLK, MOSI, and CSB) are tri-stated so an external programmer can drive the flash pins without bus contention.
- `whoami_pulse_o` is suppressed since `boot_started_o` never asserts while in reset.
This allows an external USB-to-SPI bridge to safely reprogram the flash. When pass-through is released and reset is cycled, the bootloader runs a clean boot from the newly programmed flash contents.
 
## Verification
 
Run from the repo root:
 
```bash
make test-boot          # behavioral tests against hand-written mock flash
make test-boot-flash    # hardware-accurate tests against Cypress S25FL128L vendor model
make test-boot-mem      # end-to-end integration: flash → bootloader → SRAM macros
make test-boot-whoami   # WhoAmI handshake integration with directory interfaces
```
 
Tests cover reset behavior, complete boot transfers, pass-through mode, mid-boot interruption, boot recovery after reprogramming, Cypress flash model interaction, SRAM readback verification, WhoAmI pulse timing and handshake correctness, startup clear window enforcement, and pad routing at the chip level.
 
The Cypress S25FL128L Verilog model files (`s25fl128l.v`, `s25fl128lSECR.mem`) are proprietary and not committed to the repository. Place them in `src/housekeeping/cypress_model/` before running `test-boot-flash`, `test-boot-mem`, or `test-boot-whoami`.
 
## OMM_CPU Status
 
`OMM_CPU` currently has no SPI bootloader in its top-level RTL. Its PicoRV32 reset is held until local SRAM initialization finishes and a `boot_done` signal is received from the interposer die over a dedicated pad, then the CPU starts execution at address `0x0000_0000`. The repository includes RISC-V stress test programs under `firmware/stress_tests`, but a complete hardware firmware load path is still open work for that repository.
 
