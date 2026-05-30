# Python Model

The main executable system model lives in `OMM/cocotb/emulation`. It is the best current reference for intended full-system behavior across cores, caches, directory, memory, MSI transitions, and arbitration.

`OMM_CPU/cocotb/emulation` contains a smaller subset of Python references, mainly request types, memory, and MSI transition helpers used by endpoint tests.

## Major Model Components

| File | Purpose |
|---|---|
| `CPU.py` | Orchestrates multiple `Core` objects, memory/cache/directory connections, and test workloads. |
| `core.py` | Issues read, write, and idle/no-valid AXI-style transactions for one simulated core. |
| `memory_v2.py` | Word-addressable SRAM model with read/write strobes and a PicoRV32-like AXI-lite handler. |
| `cache_v3.py` | Private cache-controller model with MSI states, misses, upgrades, snoops, dirty flushes, and eviction helpers. |
| `directory_v2.py` | Central directory model tracking sharers, modified owner, memory writebacks, and snoop dispatch. |
| `msi_v2.py` | Golden MSI transition rules for processor events and snoop events. |
| `weighted_round_robin.py` | Python model of weighted round-robin request arbitration. |
| `sp_addr_handler.py` | Python reference for WHOAMI and MMIO special-address behavior. |
| `axi_request_types.py` | Shared transaction containers for normal memory and coherence requests. |

## Traffic Simulation

Each `Core` issues memory-like requests through a handler. The handler can be a direct memory path, an arbiter path, or the cache/directory path depending on the test. A core can also issue a no-valid request so all requesters remain cycle-synchronized during arbitration tests.

The model is useful because it keeps the high-level intended behavior explicit while the RTL pieces are still being integrated.

## Memory Controller Model

`MemoryController` stores words in a Python dictionary. Reads return little-endian 32-bit words. Writes use byte strobes so partial writes can update only selected bytes. The `axi_handler` treats `wstrb == 0` as a read and nonzero `wstrb` as a write.

## Arbitration

The weighted round-robin model grants one active requester at a time. Per-requester weights control how many grants a requester can receive before rotation. With equal weights, this behaves like standard round-robin arbitration and prevents starvation when multiple cores are active.

## MSI Coherence Model

The Python MSI model defines:

- Processor events: local read and write requests.
- Snoop events: remote read, exclusive read, and upgrade requests.
- Coherence commands: `BusRd`, `BusRDX`, `BusUPGR`, eviction commands, and snoop acknowledgements.

The directory model uses these rules to decide when to add sharers, transfer modified ownership, invalidate peer caches, request dirty data, and update backing memory.

## Relation to RTL

- Cocotb tests compare several RTL state machines against these Python golden rules.
- The Python directory/cache model is more complete as a system-level reference than either single RTL top-level currently is.
- When RTL behavior changes, update the Python model or explicitly document why the RTL intentionally diverges.
