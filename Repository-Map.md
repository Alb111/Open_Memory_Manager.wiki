# Repository Map

This page is a structural map of the two source repositories used by the wiki.

## OMM

```text
OMM/
  README.md
  Makefile
  src/
    chip_top.sv
    chip_core.sv
    arb/
    directory_controller/
    housekeeping/
    interposer_interface/
    mem_ctrl/
    slot_defines.svh
  cocotb/
    *_tb.py
    emulation/
    models/
  librelane/
    config.yaml
    chip_top.sdc
    pad_cfg.tcl
    pdn_cfg.tcl
    slots/slot_1x1.yaml
  ip/
    gf180mcu_ws_ip__id/
    gf180mcu_ws_ip__logo/
  scripts/
  final/
```

### Important OMM Paths

| Path | Notes |
|---|---|
| `src/chip_top.sv` | 1x1 pad-ring top level with clock/reset pads, 52 bidirectional signal pads, chip ID, and logo macros. |
| `src/chip_core.sv` | Directory/memory-side integration. |
| `src/housekeeping` | SPI bootloader and flash-model test wrappers. |
| `src/directory_controller` | MSI directory controller plus reference markdown. |
| `src/interposer_interface` | Serializer and packet interface RTL. |
| `src/mem_ctrl` | `directory_mem`, 2048x32 backing memory, and 64x8 metadata SRAM wrappers. |
| `cocotb/emulation` | Full-system Python model. |
| `cocotb/models` | Lightweight GF180 SRAM fallback models used by some simulations. |
| `librelane/config.yaml` | Source list, macro placement, PDK macro setup, timing/PDN controls. |
| `final/` | Generated physical design views from the current flow snapshot. |

## OMM_CPU

```text
OMM_CPU/
  README.md
  Makefile
  ip/
    picorv32/
    gf180mcu_ws_ip__id/
    gf180mcu_ws_ip__logo/
  src/
    chip_top.sv
    chip_core.sv
    cache_controller/
    dft/
    interposer_interface/
    mem_ctrl/
    sp_addr_handling/
    slot_defines.svh
  firmware/
    stress_tests/
  cocotb/
    *_tb.py
    emulation/
    models/
  librelane/
    config.yaml
    chip_top.sdc
    pdn_cfg.tcl
    slots/slot_0p5x0p5.yaml
  scripts/
  final/
```

### Important OMM_CPU Paths

| Path | Notes |
|---|---|
| `src/chip_top.sv` | 0p5x0p5 pad-ring top level. |
| `src/chip_core.sv` | PicoRV32 endpoint integration. |
| `src/dft/scan_chain.sv` | 128-bit scan chain. |
| `src/sp_addr_handling` | WHOAMI, MMIO, and flush address decode. |
| `src/cache_controller` | Endpoint cache controller and MSI helpers. |
| `src/mem_ctrl` | Cache data/tag SRAM wrappers. |
| `firmware/stress_tests` | Small RV32IM assembly programs for GPIO bring-up and coherence/interposer stress. |
| `ip/picorv32/picorv32.v` | Imported PicoRV32 CPU core. |
| `scripts/show_openroad_max_violations.py` | Helper for grouping max slew/cap metrics from LibreLane run artifacts. |
| `final/` | Generated physical design views from the current flow snapshot. |

## Wiki Scope

The wiki documents both repositories together because they are parts of the same project. When behavior differs, pages name the repository explicitly.
