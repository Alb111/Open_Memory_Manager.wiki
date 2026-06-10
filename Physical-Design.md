# Physical Design

Both repositories target GF180MCU through the LibreLane/OpenROAD-style flow and a wafer.space pad-ring template.

## Common Flow

From either repo:

```bash
nix-shell
make librelane
make librelane-openroad
make librelane-klayout
```

Useful supporting targets:

```bash
make clone-pdk
make librelane-nodrc
make librelane-klayoutdrc
make librelane-magicdrc
make librelane-padring
make render-image
```

`make librelane` writes final views into `final/`.

## OMM Physical Setup

| Item | Value |
|---|---|
| Slot | `1x1` |
| Die area | `[0, 0, 3932, 5122]` |
| Core area | `[442, 442, 3490, 4680]` |
| Clock period | 50 ns |
| Clock net | `clk_pad/Y` |
| Main SRAM macros | 16 x `gf180mcu_fd_ip_sram__sram512x8m8wm1` plus 3 x `gf180mcu_fd_ip_sram__sram64x8m8wm1` metadata SRAMs |
| Hard macros | wafer.space chip ID and logo |

`OMM/librelane/config.yaml` contains explicit SRAM macro placement for the 4x4 backing-memory grid and the three metadata SRAMs inside `directory_mem`, PDN setup, pad configuration, and final view export.

Current development notes:

- The current `final/metrics.csv` reports zero flow errors, zero setup/hold violation counts, and zero LVS/DRC error counts in the generated snapshot.
- Lint warnings and max slew/cap violations are still present. Treat the run as a development snapshot, not final signoff.
- The SRAM macro placement includes a small uniform X nudge intended to avoid marginal M3 spacing at SRAM edges.

## OMM_CPU Physical Setup

| Item | Value |
|---|---|
| Slot | `0p5x0p5` |
| Die area | `[0, 0, 1936, 2531]` |
| Core area | `[442, 442, 1494, 2089]` |
| Clock period | 50 ns |
| Clock net | `clk_pad/Y` |
| Main macros | 512x8 data SRAM, 64x8 tag SRAM, chip ID, logo |

`OMM_CPU/librelane/config.yaml` includes the PicoRV32 source, cache-memory SRAM macro definitions, scan-chain source, and the cache/MMIO/interposer RTL file list.

Current development notes:

- The current active tree has no DLL source file or DLL macro-placement file.
- `final/metrics.csv` currently reports zero flow errors and no setup or hold timing violations, but reports lint warnings plus max slew/cap violations. Treat this as unfinished closure.

## Final View Contents

Both repos currently contain:

| `final/` path | Purpose |
|---|---|
| `gds/chip_top.gds` | Main GDS stream. |
| `def/chip_top.def` | Routed DEF. |
| `odb/chip_top.odb` | OpenDB database. |
| `nl/chip_top.nl.v` | Netlist. |
| `pnl/chip_top.pnl.v` | Powered netlist. |
| `sdc/chip_top.sdc` | Final constraints. |
| `spice/chip_top.spice` | Extracted SPICE. |
| `render/chip_top.png` | Rendered layout image. |
| `metrics.csv` / `metrics.json` | Flow metrics snapshot. |

## Signoff Checklist Still Open

- Run current DRC/LVS/precheck with the intended final configs.
- Review all warnings and electrical-rule violations.
- Confirm pad assignments against the intended board/package.
- Re-run gate-level simulation after regenerating `final/`.
- Keep physical placement constraints for SRAM macros under version control.
