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
    msi_protocol/
    slot_defines.svh
  cocotb/
    *_tb.py
    emulation/
  librelane/
    config.yaml
    chip_top.sdc
    pad_cfg.tcl
    pdn_cfg.tcl
    slots/slot_1x1.yaml
  scripts/
  final/
  pictures/
```

### Important OMM Paths

| Path | Notes |
|---|---|
| `src/chip_top.sv` | Pad-ring top level and hard macro instantiation. |
| `src/chip_core.sv` | Directory/memory-side integration. |
| `src/housekeeping` | SPI bootloader and flash-model test wrappers. |
| `src/directory_controller` | MSI directory controller plus reference markdown. |
| `src/interposer_interface` | Serializer and packet interface RTL. |
| `src/mem_ctrl` | 2048x32 memory built from GF180 SRAM macros. |
| `cocotb/emulation` | Full-system Python model. |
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
    clocking/
    dft/
    interposer_interface/
    mem_ctrl/
    sp_addr_handling/
    slot_defines.svh
  cocotb/
    *_tb.py
    emulation/
  librelane/
    config.yaml
    chip_top.sdc
    dll_macro_placement.cfg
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
| `src/clocking/digital_dll.sv` | DLL clock path and delay chain. |
| `src/dft/scan_chain.sv` | 128-bit scan chain. |
| `src/sp_addr_handling` | WHOAMI, MMIO, and flush address decode. |
| `src/cache_controller` | Endpoint cache controller and MSI helpers. |
| `src/mem_ctrl` | Cache data/tag SRAM wrappers. |
| `ip/picorv32/picorv32.v` | Imported PicoRV32 CPU core. |
| `librelane/dll_macro_placement.cfg` | Explicit placement for DLL delay cells. |
| `final/` | Generated physical design views from the current flow snapshot. |

## Wiki Scope

The wiki documents both repositories together because they are parts of the same project. When behavior differs, pages name the repository explicitly.
