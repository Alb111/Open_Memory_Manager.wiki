# Description
The special address handler goes between the core and the cache controller. It intercepts special addresses that aren't directed to main memory, and fulfills those requests. If the address requested by the core is not in the special address space, it passes the request to the cache controller

| **Special Address**        | **Register Name** | **Description**                           |
| -------------------------- | ----------------- | ----------------------------------------- |
| `8000_0000`                | **WHOAMI**        | Device identification/signature register. |
| `8000_0018`                | **GPIO CSR**      | Direction of GPIO pins. Out: 1, In: 0     |
| `8000_0010` to `8000_0017` | **GPIO DATA**     | Data Adresses GPIO 0-7.                   |
# Who Am I Register
This register is tied to a pin off chip. Within the interposer it is tied to either low (core 0) or high (core 1). Since both cores start with their program counter at 0, and since the picorv32 cores have no concept of cpu id, the who am i register is required to branch each core into its task.

At the start of any program, the cores must load the value of the WHOAMI register. This way even with the same instruction the cores will load different values. After the value is loaded each core can branch to it's own instructions. Here is an assembly example to visualize:

```
# load value of WhoAmI (differs based on core id)
lw t1, 0(0x8000_0000)

# branch if not zero (split program counters of each core)
bnez t1, core_1

core_0:
... core 0 tasks ...

core_1:
... core 1 tasks ...
```
# GPIO CSR
The GPIO control status register holds the IO direction for the GPIO pins, 0 to configure a pin as an input, and 1 to configure a pin as an output. The least significant 8 bits of the wdata from the memory request correspond to the 8 GPIO pins. For example writing `0b0001_0101` in wdata\[7:0\] to the address `0x8000_0018` will set pins 0, 2, & 4 to outputs while the rest will be configured to inputs. Outputs can be written to by the CPU while inputs are configured to read only, and will not be changed by a write request from the CPU without changing it's configuration.
# GPIO DATA
Each pin has it's own address from `8000_0010` to `8000_0017`. The handler will only fulfill write requests to addresses that are configured to outputs. The CPU can however read any of the addresses regardless of configuration. When writing to a GPIO register, only the least significant bit is considered. The value of wdata\[0\] is written to the requested register. When fulfilling a read request, only rdata\[0\] is set the the value of the requested register.