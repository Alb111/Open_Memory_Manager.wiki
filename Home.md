# OpenMM documentation

![alt](https://github.com/Alb111/Open_Memory_Manager/blob/main/pictures/Architechure2.png)

## Python Model

### RISC-V Core simulation
Emulates simple RISC-V ISA memory instructions. Using Async python cores, we simulate each core requesting different memories and stressing the system. From there we can integrate testing.


### Memory Controller
Implements a simple word addressable SRAM model with an native PicoR32 compatible AXI-4 Lite interface. We achieved this through python by using dictionary-based mapping to our memory pool module. Reads and Writes data in little endian format, for full or partial chunks of the memory to be interfaced with at a time. The axi handler processes incoming memory requests, performing reads when the write strobe is zero and writes otherwise, and asserts the ready signal once the operation completes.

### Arbitration
Utilizing Weighted Round Robin Arbitration


### MSI Directory Cache Coherence 



### Memory/cache pool simulation
Simulates a memory in python utilizing a python 

### AXI interface

### Serial Interposer Communication


## RTL Model

### RISC-V Core simulation
### Memory Controller
### Arbitration
### MESI Cache Coherence 
### Memory/cache pool simulation
### AXI interface
### Serial Interposer Communication
