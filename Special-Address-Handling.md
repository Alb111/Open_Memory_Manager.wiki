# Special Address Handling

The special address handler is currently implemented in `OMM_CPU/src/sp_addr_handling` and modeled in `OMM/cocotb/emulation/sp_addr_handler.py`.

It sits between PicoRV32 and the cache controller. Special addresses are answered locally; all other addresses pass through to the normal cache path.

## OMM_CPU Address Table

| Address | Name | Access | Description |
|---:|---|---|---|
| `0x8000_0000` | WHOAMI | read | Returns `{24'h0, cpu_id_i}`. The current endpoint supplies `cpu_id_i` from `cache_interface`. |
| `0x8000_0010` to `0x8000_0017` | MMIO data | read/write | One address per GPIO pin. Writes affect only pins configured as outputs. Reads return output register state for outputs or live pin state for inputs. |
| `0x8000_0018` | MMIO CSR | read/write | GPIO direction register. Bit value `1` means output, `0` means input. |
| `0x8000_0020` | Flush | read/write handshake | Issues a cache flush request through `flush_valid_o`; completes when `flush_ready_i` is high. The current RTL latches the special-address word itself as `flush_addr_o`. |

## GPIO Mapping

In `OMM_CPU/chip_core`, GPIO is mapped to:

```text
bidir[23:30] <-> gpio[7:0]
```

Direction is controlled by the MMIO CSR at `0x8000_0018`.

## Behavior

- A transaction is special if it targets WHOAMI, MMIO, or flush.
- Special reads/writes do not assert the downstream cache `pass_mem_valid`.
- Non-special transactions pass `mem_addr`, `mem_wdata`, and `mem_wstrb` through unchanged.
- MMIO and WHOAMI are always ready.
- Flush readiness is controlled by the cache controller through `flush_ready_i`.

## Example Startup Use

Both cores in a future multi-core system can start from the same program counter and branch based on WHOAMI:

```asm
# Load the endpoint/core id from WHOAMI.
li   t0, 0x80000000
lw   t1, 0(t0)

# Branch if this is not core 0.
bnez t1, core_1
```

## Current Repo Split

- `OMM_CPU` has the active RTL implementation.
- `OMM` has the Python reference model and an older/stale cocotb target, but its current top-level RTL does not instantiate `sp_addr_handler`.
