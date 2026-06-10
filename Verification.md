# Verification

Both repositories use cocotb with Icarus Verilog for RTL tests. The tests are block-heavy today; full multi-chip or full multi-core integration coverage is still incomplete.

## OMM Verification Targets

Run from `OMM/`.

| Target | Coverage |
|---|---|
| `make sim` | Top-level RTL simulation through `cocotb/chip_top_tb.py`. |
| `make sim-gl` | Gate-level simulation using `final/` views. |
| `make sim-sdf` | Gate-level SDF timing simulation using `final/sdf/<corner>/chip_top__<corner>.sdf`. |
| `make test-mem` | Memory controller tests. |
| `make test-mem64x8` | 64x8 metadata SRAM wrapper tests. |
| `make test-metadata-sram` | Alias for `test-mem64x8`. |
| `make test-directory-mem` | `directory_mem` metadata/backing-memory wrapper tests. |
| `make test-arb` | Weighted round-robin arbiter tests. |
| `make test-tserializer` | Transmit serializer tests. |
| `make test-rserializer` | Receive serializer tests. |
| `make test-directory-interface` | Directory-side packet interface tests. |
| `make test-directory-controller` | Directory controller coherence tests. |
| `make test-boot` | Housekeeping boot controller tests. |
| `make test-boot-flash` | Bootloader against Cypress flash model. |
| `make test-boot-mem` | Bootloader-to-memory integration tests. |
| `make test-all` | Pytest wrapper for the current main cocotb suite. |
| `make emulate` | Runs the Python system model. |

The current `OMM` cocotb tree covers boot, backing memory, metadata SRAMs, `directory_mem`, serializers, directory interface, directory controller, WRR arbitration, and a top-level chip test that checks pad behavior, boot SPI activity, DFT loopback, gate-level mode, and SDF mode.

## OMM_CPU Verification Targets

Run from `OMM_CPU/`.

| Target | Coverage |
|---|---|
| `make sim` | Top-level RTL simulation through `cocotb/chip_top_tb.py`. |
| `make sim-gl` | Gate-level simulation using `final/` views. |
| `make sim-sdf` | Gate-level SDF timing simulation. Strips `INTERCONNECT` records by default through `SDF_INTERCONNECT=0` and logs to `cocotb/sim_build/chip_top_sdf.log`. |
| `make test-chip-top` | Pad directions, serial pad paths, scan shift/capture, and CPU reset gating. |
| `make test-cache-controller` | Local cache-controller reads, writes, misses, upgrades, snoops, and byte strobes. |
| `make test-cache-interface` | Cache-side serialized packet interface. |
| `make test-cache-mem` | Cache memory data/tag/state wrapper tests. |
| `make test-cache-sram` | Randomized SRAM golden-model test. |
| `make test-mem128x32` | 128x32 memory controller timing and byte writes. |
| `make test-two-port-cache-mem` | Two-port cache memory arbitration/stress tests. |
| `make test-mem-ctrl-128x4` | Tag/state memory controller tests. |
| `make test-on-processor-event-state-machine` | Processor-side MSI state-machine tests. |
| `make test-on-snoop-event-state-machine` | Snoop-side MSI state-machine tests. |
| `make test-sp-handler` | WHOAMI, GPIO MMIO, flush, and pass-through special-address tests. |
| `make test-all` | Runs `cache_mem`, cache SRAM, `mem128x32`, tag memory, two-port cache memory, processor/snoop state machines, cache controller, cache interface, special-address handler, and chip-top tests. |

## Practical Verification Notes

- Prefer repository Make targets over manually invoking testbench files because the Makefile sets PDK and slot environment variables.
- `sim-gl` depends on current generated views in `final/`.
- `sim-sdf` also depends on `final/sdf`. In `OMM_CPU`, the default Icarus path removes `INTERCONNECT` annotations unless `SDF_INTERCONNECT=1` is set.
- For physical-flow validation, use `nix-shell --run "make librelane"` from the repo root.
- Keep Python golden models aligned with RTL changes, especially for MSI transitions and memory write strobes.

## Current Gaps

- The endpoint and directory-side repositories are not tested as one complete system in the current tree.
- Firmware/software execution coverage is limited.
- Some tests exercise wrappers or local behavior while protocol-level multi-agent timing remains a work item.
