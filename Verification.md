# Verification

Both repositories use cocotb with Icarus Verilog for RTL tests. The tests are block-heavy today; full multi-chip or full multi-core integration coverage is still incomplete.

## OMM Verification Targets

Run from `OMM/`.

| Target | Coverage |
|---|---|
| `make sim` | Top-level RTL simulation through `cocotb/chip_top_tb.py`. |
| `make sim-gl` | Gate-level simulation using `final/` views. |
| `make test-mem` | Memory controller tests. |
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

The current `OMM` cocotb tree covers boot, memory, serializers, directory interface, directory controller, WRR arbitration, MSI state machines, and a top-level chip smoke test.

## OMM_CPU Verification Targets

Run from `OMM_CPU/`.

| Target | Coverage |
|---|---|
| `make sim` | Top-level RTL simulation through `cocotb/chip_top_tb.py`. |
| `make sim-gl` | Gate-level simulation using `final/` views. |
| `make test-chip-top` | Pad directions, serial pad paths, scan shift/capture, and CPU reset gating. |
| `make test-digital-dll` | DLL bypass, controller behavior, and disable behavior. |
| `make test-cache-controller` | Local cache-controller reads, writes, misses, upgrades, snoops, and byte strobes. |
| `make test-cache-interface` | Cache-side serialized packet interface. |
| `make test-cache-mem` | Cache memory data/tag/state wrapper tests. |
| `make test-cache-sram` | Randomized SRAM golden-model test. |
| `make test-mem128x32` | 128x32 memory controller timing and byte writes. |
| `make test-mem-ctrl-512` | 512x32-style memory-controller test target. |
| `make test-two-port-cache-mem` | Two-port cache memory arbitration/stress tests. |
| `make test-mem-ctrl-128x4` | Tag/state memory controller tests. |
| `make test-all` | Runs the checked-in `test_all_cocotb.py` script. This is a subset runner for DLL, cache memory, cache SRAM, two-port cache memory, tag memory, and cache interface tests. |

## Practical Verification Notes

- Prefer repository Make targets over manually invoking testbench files because the Makefile sets PDK and slot environment variables.
- `sim-gl` depends on current generated views in `final/`.
- For physical-flow validation, use `nix-shell --run "make librelane"` from the repo root.
- Keep Python golden models aligned with RTL changes, especially for MSI transitions and memory write strobes.

## Current Gaps

- The endpoint and directory-side repositories are not tested as one complete system in the current tree.
- Firmware/software execution coverage is limited.
- Some tests exercise wrappers or local behavior while protocol-level multi-agent timing remains a work item.
