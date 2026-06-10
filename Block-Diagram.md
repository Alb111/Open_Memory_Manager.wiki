# Block Diagram

## Repository Relationship

```mermaid
flowchart LR
    PY[OMM Python model] --> PROTO[MSI protocol and request formats]
    PROTO --> DIR[OMM directory/memory RTL]
    PROTO --> CPU[OMM_CPU endpoint RTL]
    CPU <-->|serialized cache link concept| DIR
```

## OMM Directory/Memory Track

```mermaid
flowchart TD
    pads[GF180 pad ring<br/>clk, reset, 52 bidir signal pads] --> core[chip_core]
    core --> hk[housekeeping_top<br/>SPI flash boot]
    hk --> memmux[boot/debug memory mux]
    core --> di0[directory_interface 0]
    core --> di1[directory_interface 1]
    di0 --> dir[directory_controller]
    di1 --> dir
    dir --> dmem[directory_mem<br/>metadata + backing memory routing]
    memmux --> dmem
    dmem --> meta[metadata SRAM<br/>3 x 64x8 macros]
    dmem --> mem[mem_ctrl_2048x32<br/>16 x 512x8 SRAM macros]
    dir --> di0
    dir --> di1
```

## OMM_CPU Endpoint Track

```mermaid
flowchart TD
    pads[48 bidir pads<br/>clock and reset] --> core[chip_core]
    core --> cpu[PicoRV32 RV32IM]
    cpu --> sp[sp_addr_handler<br/>WHOAMI, MMIO, flush]
    sp --> cache[cache_controller]
    cache --> cmem[cache_mem<br/>data + tag/state SRAM]
    cache --> ci[cache_interface]
    ci --> serial[9-bit serial link pins]
    sp --> gpio[GPIO bidir 23..30]
    core --> scan[128-bit scan_chain]
    scan --> scanpads[scan pads 31..34]
```

## Notes

- The diagrams show current repository structure, not a final integrated ASIC.
- Existing SVG design sketches are still present in `OMM/pictures`, but the wiki now uses text diagrams so the structure stays editable as the RTL changes.
