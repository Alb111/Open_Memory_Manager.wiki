# OpenMM documentation

## About This Project

**OpenMM** is an open-source memory management system designed and built as a senior capstone project for **CSE 127A/B at UC Santa Cruz**. The project implements a full-featured shared memory controller system being utilized by two PicoRV32 cores. Our model consists of Python (simulation model) and RTL (hardware design).

## Collaborators

| Name | GitHub |
|------|--------|
| Nicholas Gaither | [@nsgaither](https://github.com/nsgaither) |
| Albert Felix | [@Alb111](https://github.com/Alb111) |
| Saanj Shetty | [@saanj135](https://github.com/saanj135) |
| Jack Wong | [@DancyPancy](https://github.com/DancyPancy) |
| Rishikesh Sethuraman | [@DaDurpyDude](https://github.com/DaDurpyDude) |


# Overview

## Architecture layout

| Top-level Architechure | Low-level Architechure w/ Signals|
| :---: | :---: |
| <img src="https://github.com/Alb111/Open_Memory_Manager/blob/main/pictures/Architechure.svg" width="90%"> | <img src="https://github.com/Alb111/Open_Memory_Manager/blob/main/pictures/full design.svg" width="250%"> |

## Python Model

### Traffic simulation
Each Core represents an independent processor that can issue read or write memory transactions by constructing AXI-style request packets and sending them to a provided handler. The handler connects the core to the arbitration layer, which determines whether the request is granted access to memory during that cycle. If a core has no work to perform in a given cycle, it can issue a “no valid request” transaction, allowing the arbitration mechanism to remain synchronized across all cores. Within the python model, the CPU class is orchestrating while Core is receiving which task and ties together the components of the memory controller, and then simulates workloads through the entire model. This allows for a multi-core approach to the simulation, and allows for a testing model of the system.


### Memory Controller
Implements a simple word addressable SRAM model with an native PicoR32 compatible AXI-4 Lite interface. We achieved this through python by using dictionary-based mapping to our memory pool module. Reads and Writes data in little endian format, for full or partial chunks of the memory to be interfaced with at a time. The axi handler processes incoming memory requests, performing reads when the write strobe is zero and writes otherwise, and asserts the ready signal once the operation completes.

### Arbitration
We used a Weighted Round Robin Arbiter, a control component used when multiple requesters (such as CPU cores or bus masters) are competing for access to a single shared memory. Each requester is assigned a weight that determines how many requests it is allowed to win access during a scheduling cycle. The arbiter collects all incoming requests, examines which requesters are actively asking for service, and selects one according to a rotating priority scheme that uses configured weights. This ensures that the system allocates bandwidth fairly, and preventing a core from being starved of memory, while still keeping memory intensive tasks at a priority.

The arbiter waits until all requesters have submitted their requests for the current arbitration round, determines which requester should be granted access based on its weighted scheduling state. The internal state tracks how many “credits” remain. After a grant is issued, that requester’s transaction is forwarded to the shared AXI handler. Meanwhile all other requesters are held back for that arbitration cycle. The AXI handler then processes the granted transaction and returns the response exclusively to the winning requester, preserving the illusion that each core has private access to the bus.

### MSI Directory Cache Coherence
Implements the coherence layer used by the python model so that private caches across multiple cores observe a consistent view of shared memory. This design uses a centralized directory with per core cache controllers and a shared MSI transition engine. All coherence traffic follows the same AXI style request structure already used in the project, so integration with the CPU model, shared SRAM model, and interposer model stays consistent.

#### MSI
Implements the protocol transition logic for the three coherence states Invalid, Shared, and Modified. The MSI module is used as a rules engine, not as the owner of cache data or directory metadata. Given a current state and an incoming event, it returns the next state, whether a coherence command must be issued, and whether a flush is required. This keeps protocol behavior in one location so both cache and directory use identical transition rules and avoid duplicated logic.

#### Cache
Implements a private per core cache controller that handles CPU reads and writes through the existing AXI fields `mem_valid`, `mem_instr`, `mem_ready`, `mem_addr`, `mem_wdata`, `mem_wstrb`, and `mem_rdata`. The cache tracks local line data and local MSI state, then consults the MSI module to decide state transitions and coherence actions. On misses or upgrades, it sends coherence commands to the directory path. On snoop requests from the directory, it updates local state and returns flush data when required by MSI semantics.

#### Directory
Implements a centralized directory controller that tracks global coherence ownership per address using compact metadata for state and sharers. It receives coherence commands from caches, applies ordered handling through the internal arbitration point, issues snoops to peer caches when invalidation or intervention is needed, and updates shared memory on dirty writeback. The directory then returns completion data through the same AXI style interface, allowing clean integration with the shared SRAM model and the interposer communication path.

### Boot Controller
Manages the transfer of program data from external Flash memory into the system’s internal SRAM. This process allows the system to fetch the program image from the external Flash so that instructions are available in local memory when the cores are released from reset.

While the transfer is in progress, the controller keeps a global reset signal asserted, which keeps the CPU cores frozen and prevents them from fetching instructions. The controller communicates with the external Flash via an SPI interface to retrieve 8-bit data packets, which it assembles into 32-bit words. These words are then muxed directly into the Memory Controller, which handles the writing of the data to the SRAM banks. Once the entire program has been successfully loaded into memory, the Boot Controller releases the core resets, allowing the CPUs to wake up and begin execution from the populated SRAM.

### Interface specification

### Data formatting

## Signals and Busses

## Error handling

## Limitations / Assumptions

#