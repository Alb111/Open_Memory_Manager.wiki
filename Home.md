# OpenMM documentation

![alt](https://github.com/Alb111/Open_Memory_Manager/blob/main/pictures/Architechure2.png)

## Python Model

### RISC-V Core simulation
Emulates simple RISC-V ISA memory instructions. Using Async python cores, we simulate each core requesting different memories and stressing the system. From there we can integrate testing.


### Memory Controller
Implements a simple word addressable SRAM model with an native PicoR32 compatible AXI-4 Lite interface. We achieved this through python by using dictionary-based mapping to our memory pool module. Reads and Writes data in little endian format, for full or partial chunks of the memory to be interfaced with at a time. The axi handler processes incoming memory requests, performing reads when the write strobe is zero and writes otherwise, and asserts the ready signal once the operation completes.

### Arbitration
Utilizing Weighted Round Robin Arbiter, a control component used when add weights to multiple requesters (such as CPU cores or bus masters) when competing for access to a single shared memory. Each requester is assigned a weight that determines how many requests it is allowed to win access during a scheduling cycle. The arbiter collects all incoming requests, examines which requesters are actively asking for service, and selects one according to a rotating priority scheme that uses configured weights. This ensures that the system is still high bandwidth distributed, and preventing a core from being starved of memory.

The arbiter waits until all requesters have submitted their requests for the current arbitration round, determines which requester should be granted access based on its weighted scheduling state, and forwards only that request to the shared resource handler. The internal state determines whose turn it is and how many “credits” remain. After a grant is issued, the system resets for the next round.

### MSI Directory Cache Coherence 


### AXI interface

### Serial Interposer Communication
