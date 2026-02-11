# OpenMM documentation

![alt](https://github.com/Alb111/Open_Memory_Manager/blob/main/pictures/Architechure2.png)

## Python Model

### RISC-V Core simulation
Emulates simple RISC-V ISA memory instructions. Using Async python cores, we simulate each core requesting different memories and stressing the system. From there we can integrate testing.


### Memory Controller
Implements a simple word addressable SRAM model with an native PicoR32 compatible AXI-4 Lite interface. We achieved this through python by using dictionary-based mapping to our memory pool module. Reads and Writes data in little endian format, for full or partial chunks of the memory to be interfaced with at a time. The axi handler processes incoming memory requests, performing reads when the write strobe is zero and writes otherwise, and asserts the ready signal once the operation completes.

### Arbitration
We used a Weighted Round Robin Arbiter, a control component used when multiple requesters (such as CPU cores or bus masters) are competing for access to a single shared memory. Each requester is assigned a weight that determines how many requests it is allowed to win access during a scheduling cycle. The arbiter collects all incoming requests, examines which requesters are actively asking for service, and selects one according to a rotating priority scheme that uses configured weights. This ensures that the system allocates bandwidth fairly, and preventing a core from being starved of memory, while still keeping memory intensive tasks at a priority.

The arbiter waits until all requesters have submitted their requests for the current arbitration round, determines which requester should be granted access based on its weighted scheduling state. The internal state tracks how many “credits” remain. After a grant is issued, that requester’s transaction is forwarded to the shared AXI handler. Meanwhile all other requesters are held back for that arbitration cycle. The AXI handler then processes the granted transaction and returns the response exclusively to the winning requester, preserving the illusion that each core has private access to the bus.

### MSI Directory Cache Coherence 


### AXI interface

### Serial Interposer Communication
