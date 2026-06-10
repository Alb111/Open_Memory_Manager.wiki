# RTL Model

This page describes the current SystemVerilog structure in both source repositories.

## OMM RTL Structure

Main source path: `OMM/src`.

| Path | Purpose |
|---|---|
| `chip_top.sv` | GF180MCU pad-ring wrapper. Instantiates clock/reset pads, bidirectional signal pads, `chip_core`, chip ID, and wafer.space logo. |
| `chip_core.sv` | Directory/memory-side integration point. Connects boot logic, directory interfaces, directory controller, SRAM memory controller, and top-level pad functions. |
| `housekeeping/` | SPI bootloader and pass-through flash access logic. |
| `directory_controller/` | MSI directory controller plus design notes. |
| `interposer_interface/` | `tserializer`, `rserializer`, `directory_interface`, and lossy pipe helper. |
| `mem_ctrl/` | `directory_mem`, `mem64x8`, 512x32, and 2048x32 SRAM-backed memory controllers. |
| `arb/` | Weighted round-robin arbiter. |

### OMM Top-Level Pads

`slot_1x1` defines:

| Pad class | Count |
|---|---:|
| `DVDD` | 10 |
| `DVSS` | 10 |
| Dedicated clock/reset pads | 2 |
| Input-only signal pads | 0 |
| Bidirectional signal pads | 52 |
| Analog signal pads | 0 |

`chip_core` currently assigns the following functional pins:

| Pin | Direction | Current function |
|---|---|---|
| `bidir[0]` | output | Trap/status LED placeholder. |
| `bidir[1]` | output | SPI flash `SCLK`. |
| `bidir[2]` | output | SPI flash `MOSI`. |
| `bidir[3]` | output | SPI flash chip select. |
| `bidir[4]` | output | DFT output looped from DFT input. |
| `bidir[40]` | input | SPI flash `MISO` for boot. |
| `bidir[41]` | input | Debug/pass-through mode. |
| `bidir[42]` | input | DFT input. |

Pads `5..39` and `43..51` are present in the pad ring but are not all assigned to final product functions yet.

### OMM Memory System

`directory_mem` is the current directory storage boundary. It sends metadata accesses for line indices `0..127` to `mem64x8`, which is built from three `gf180mcu_fd_ip_sram__sram64x8m8wm1` macros. It sends backing-memory accesses to `mem_ctrl_2048x32`.

`mem_ctrl_2048x32` selects one of four `mem_ctrl_512x32` banks using address bits `[10:9]`. Each 512x32 block uses four `gf180mcu_fd_ip_sram__sram512x8m8wm1` macros, one per byte lane, for 16 SRAM macros total.

The directory controller uses the `directory_mem` address map for metadata and per-cache backup data. See [Memory Map](Memory-Map).

## OMM_CPU RTL Structure

Main source path: `OMM_CPU/src`.

| Path | Purpose |
|---|---|
| `chip_top.sv` | 0p5x0p5 GF180MCU pad-ring wrapper with clock, reset, and 48 bidirectional signal pads. |
| `chip_core.sv` | CPU endpoint integration: PicoRV32, special address handler, cache controller, cache interface, GPIO, and scan chain. |
| `dft/scan_chain.sv` | 128-bit scan/capture chain. |
| `cache_controller/` | MSI-style local cache controller and support state machines. |
| `interposer_interface/` | Cache-side serializer/deserializer link. |
| `mem_ctrl/` | Data, tag/state, and two-port cache memory wrappers around GF180 SRAM macros. |
| `sp_addr_handling/` | WHOAMI, MMIO GPIO, and flush special-address handling. |

### OMM_CPU Pad Map

`slot_0p5x0p5` defines 3 `DVDD`, 3 `DVSS`, and 48 bidirectional pads.

| Pad range | Direction in current RTL | Function |
|---|---|---|
| `bidir[0]` | input | Debug input. |
| `bidir[2:10]` | input | Serialized cache-interface input data. |
| `bidir[11]` | input | Serialized request input. |
| `bidir[12:20]` | output | Serialized cache-interface output data. |
| `bidir[21]` | output | Serialized request output. |
| `bidir[22]` | output | PicoRV32 trap output. |
| `bidir[23:30]` | bidirectional | 8 GPIO pins controlled through MMIO. |
| `bidir[31]` | input | `scan_mode`. Pulled down by default. |
| `bidir[32]` | input | `scan_enable`. Pulled down by default. |
| `bidir[33]` | input | `scan_in`. Pulled down by default. |
| `bidir[34]` | output in scan mode | `scan_out`. |
| `bidir[35:47]` | unassigned/spare | Reserved for future use. |

### OMM_CPU CPU Path

The current CPU path is:

```text
PicoRV32
  -> sp_addr_handler
  -> cache_controller
  -> cache_interface
  -> serialized bidir pads
```

`sp_addr_handler` intercepts special addresses before normal cache access. Non-special accesses pass through to the cache controller.

The CPU reset is held until the SRAM wrappers complete their reset/clear sequence. `chip_core` currently waits 513 pad-clock cycles before releasing the CPU.

### OMM_CPU Clocking

The current active checkout uses the pad-derived clock directly inside `chip_core`. Older notes about `digital_dll` and DLL macro placement do not match the present `src/` and `librelane/` file lists.

## Shared RTL Conventions

- Native CPU and memory transactions use PicoRV32-style valid/ready signals with `mem_valid`, `mem_ready`, `mem_addr`, `mem_wdata`, `mem_wstrb`, and `mem_rdata`.
- Coherence messages use one-hot command encodings in RTL.
- Serial interfaces use a request line plus a 9-bit parallel serial lane group in the current parameterization.
- Most modules are written as synthesizable SystemVerilog and are listed explicitly in each repository's `librelane/config.yaml`.

## Known RTL Gaps

- `OMM` and `OMM_CPU` are not yet one unified top-level design.
- Some blocks have stronger unit coverage than top-level integration coverage.
- The current CPU/cache address layout uses a small index/tag mapping intended for the prototype cache and needs reconciliation before running real software workloads.
