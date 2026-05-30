# Open Memory Manager Wiki

Open Memory Manager is an open-source memory-management and cache-coherence ASIC project targeting GF180MCU and the wafer.space MPW flow. The current work is split across two related repositories:

| Repository | Current role |
|---|---|
| `OMM` | Main Open Memory Manager implementation. This checkout contains the larger 1x1 GF180MCU chip shell, bootloader/housekeeping logic, directory-side coherence RTL, interposer serializers, a 2048x32 SRAM-backed memory controller, Python system model, cocotb tests, and LibreLane physical design setup. |
| `OMM_CPU` | Smaller 0p5x0p5 PicoRV32 endpoint SoC. This checkout contains one RV32IM PicoRV32 core, special address handling, cache-controller RTL, interposer cache interface, digital DLL clocking, GPIO, DFT scan chain, cocotb tests, and LibreLane physical design setup. |

These repositories are still incomplete. The documentation below describes the current checked-in structure and calls out known gaps instead of presenting the design as final tapeout-ready hardware.

## Project Status

- `OMM` has the most complete directory/memory-side structure, including boot-from-SPI support and directory-controller tests. Its current RTL does not instantiate PicoRV32 cores.
- `OMM_CPU` has the current CPU endpoint structure, including PicoRV32, cache-controller plumbing, MMIO, DLL, and scan-chain integration. It does not yet include the full directory-side system.
- Both repositories contain generated `final/` physical-design views, but signoff is still a work in progress. Treat the current metrics as development snapshots.
- The Python model in `OMM/cocotb/emulation` is still the clearest full-system reference for CPU, memory, MSI, directory, and arbitration behavior.

## Navigation

### System Structure

- [Architecture](Architecture)
- [Repository Map](Repository-Map)
- [Block Diagram](Block-Diagram)
- [RTL Model](RTL-Model)
- [Python Model](Python-Model)

### Subsystems

- [Serializer Module](Serializer-Module)
- [Bootloader](Bootloader)
- [Special Address Handling](Special-Address-Handling)
- [Memory Map](Memory-Map)
- [DFT and Scan](DFT-and-Scan)

### Implementation

- [Verification](Verification)
- [Physical Design](Physical-Design)

## Collaborators

| Name | GitHub |
|---|---|
| Nicholas Gaither | [@nsgaither](https://github.com/nsgaither) |
| Albert Felix | [@Alb111](https://github.com/Alb111) |
| Saanj Shetty | [@saanj135](https://github.com/saanj135) |
| Jack Wong | [@DancyPancy](https://github.com/DancyPancy) |
| Rishikesh Sethuraman | [@DaDurpyDude](https://github.com/DaDurpyDude) |
