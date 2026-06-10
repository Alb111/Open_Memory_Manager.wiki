# Architecture

The project currently has two hardware tracks that share protocol ideas and some RTL blocks, but they are not the same top-level design.

## Design Tracks

| Track | Top level | Slot | Main purpose |
|---|---|---:|---|
| `OMM` | `src/chip_top.sv` -> `src/chip_core.sv` | `1x1` | Directory/memory-side Open Memory Manager chip shell with bootloader, two directory-interface endpoints, MSI directory controller, metadata SRAMs, and 2048x32 backing memory. |
| `OMM_CPU` | `src/chip_top.sv` -> `src/chip_core.sv` | `0p5x0p5` | One PicoRV32 cache endpoint with local cache controller, MMIO, interposer cache interface, GPIO, and scan chain. |

The intended system is a coherent shared-memory design where CPU cache endpoints communicate with a directory/memory manager over a narrow serialized interposer-style link. In the current source tree, that system is split: `OMM_CPU` contains the CPU endpoint, while `OMM` contains the directory/memory-side implementation and the richer Python model.

## OMM: Directory/Memory-Side Chip

`OMM/src/chip_top.sv` builds a GF180MCU pad-ring wrapper around `chip_core` and keeps wafer.space ID/logo hard macros for shuttle identification.

`OMM/src/chip_core.sv` currently integrates:

- `housekeeping_top`: SPI flash bootloader and pass-through support.
- Two `directory_interface` blocks, one for each cache endpoint.
- `directory_controller`: MSI directory controller for two caches.
- `wrr_arbiter`: round-robin arbitration support.
- `tserializer` and `rserializer`: serializer smoke/plumbing instances.
- `directory_mem`: routes directory metadata accesses to three 64x8 SRAM macros and backing-memory accesses to `mem_ctrl_2048x32`.
- `mem_ctrl_2048x32`: 2048-word by 32-bit backing memory built from sixteen GF180 512x8 SRAM macros.

`OMM` currently exposes only clock, reset, and bidirectional signal pads at top level. Former input-only boot/debug/DFT functions are now carried on appended bidirectional pads.

The current `OMM` RTL does not instantiate PicoRV32 cores. CPU and cache behavior is represented by the Python model and by the serialized directory-interface ports.

## OMM_CPU: CPU Endpoint Chip

`OMM_CPU/src/chip_top.sv` builds a 48-bidirectional-pad GF180MCU wrapper around a single `chip_core`.

`OMM_CPU/src/chip_core.sv` currently integrates:

- `picorv32`: RV32IM CPU with reset held until SRAM initialization finishes.
- `sp_addr_handler`: WHOAMI, MMIO, and cache-flush special-address path.
- `cache_controller`: local MSI-style cache controller.
- `cache_interface`: serialized coherence link toward the directory side.
- `scan_chain`: 128-bit DFT chain exposed on spare bidirectional pads.
- GPIO mapping on `bidir[23:30]`.

This is a CPU/cache endpoint. It does not include the full directory controller or global memory-manager side.

## Coherence Concept

The design uses MSI-style line states:

| State | Meaning |
|---|---|
| Invalid | Local cache line is not valid. |
| Shared | One or more caches may hold a clean copy. |
| Modified | One cache owns the dirty copy. |

Cache endpoints issue commands such as `BusRd`, `BusRDX`, `BusUPGR`, `EvictClean`, and `EvictDirty`. The directory side tracks sharers/owner state, issues snoops when another cache must invalidate or provide dirty data, and sends acknowledgements back over the serialized interface.

## Current Gaps

- The CPU endpoint and directory/memory manager are not yet assembled into one complete multi-core top-level.
- Firmware boot flow is implemented in `OMM`, while the current `OMM_CPU` path starts the CPU after SRAM clear without a checked-in firmware loader.
- The current `OMM_CPU` checkout uses the pad-derived clock directly; older DLL-oriented notes no longer describe the active RTL tree.
- Some documentation and inherited template comments in the repositories still describe future intent rather than the exact current RTL.
- Physical design artifacts exist, but final signoff closure and precheck readiness should still be treated as open work.
