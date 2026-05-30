# Memory Map

This page combines the current memory and special-address information from `OMM` and `OMM_CPU`.

## OMM Directory/Memory Map

`OMM` uses `mem_ctrl_2048x32`, a 2048-word by 32-bit backing memory. The directory controller reserves the upper part of that address space for coherence metadata and stored directory data.

| Word address range | Owner | Purpose |
|---:|---|---|
| `0` to `127` | Directory controller | Coherent tracked line IDs. |
| `128` to `1791` | Normal memory path | Main memory outside the directory-controller-owned tracked-line range. |
| `1792` to `1919` | Directory controller | Metadata words, one per tracked line. |
| `1920` to `2047` | Directory controller | Stored data words, one per tracked line. |

The directory index is `request_addr[6:0]`, so the directory tracks 128 line IDs and does not currently store full tags.

### Directory Metadata Word

| Bits | Field |
|---:|---|
| `1:0` | MSI state: invalid, shared, or modified. |
| `3:2` | Sharer bits: bit 0 for cache 0, bit 1 for cache 1. |
| `4` | Modified owner: 0 for cache 0, 1 for cache 1. |
| `5` | Stored directory data valid. |
| `31:6` | Reserved/unused. |

## OMM_CPU CPU Address Path

PicoRV32 starts at:

| Setting | Value |
|---|---:|
| Reset PC | `0x0000_0000` |
| IRQ PC | `0x0000_0010` |
| Stack address parameter | `0x0000_2000` |

Normal non-special memory accesses pass through:

```text
PicoRV32 -> sp_addr_handler -> cache_controller -> cache_interface
```

The current cache prototype uses:

| Address bits | Meaning |
|---|---|
| `[6:0]` | Cache index. |
| `[8:7]` | Small prototype tag. |

This limited tag/index layout is a prototype constraint and should be revisited before running real software workloads.

## OMM_CPU Special Addresses

| Address | Function |
|---:|---|
| `0x8000_0000` | WHOAMI register. |
| `0x8000_0010` to `0x8000_0017` | GPIO data registers, one per GPIO pin. |
| `0x8000_0018` | GPIO direction CSR. |
| `0x8000_0020` | Cache flush request. |

See [Special Address Handling](Special-Address-Handling) for behavior details.

## Boot Memory

`OMM` boot logic writes flash contents starting at `SRAM_BASE_ADDR`, currently defaulting to `0x0000_0000`, and copies `BOOT_SIZE` bytes, currently defaulting to 512 bytes in `housekeeping_top`.

`OMM_CPU` does not currently include a bootloader. Its local SRAM wrappers clear during reset, and CPU reset releases after the initialization wait.
