# DFT and Scan

`OMM_CPU` contains the current scan-chain implementation. `OMM` currently has only a simple DFT input/output loopback at top level and no scan chain.

## OMM_CPU Scan Pins

The scan chain uses spare bidirectional pads in the 0p5x0p5 pinout:

| Pad | Signal | Direction |
|---|---|---|
| `bidir[31]` | `scan_mode` | input |
| `bidir[32]` | `scan_enable` | input |
| `bidir[33]` | `scan_in` | input |
| `bidir[34]` | `scan_out` | output only when `scan_mode=1` |

`scan_mode`, `scan_enable`, and `scan_in` have pull-downs enabled so the chip defaults to functional mode if the pads are undriven.

## Scan Behavior

`src/dft/scan_chain.sv` implements a 128-bit chain:

- Reset clears the chain to zero.
- When `scan_mode=0`, the chain holds its previous value.
- When `scan_mode=1` and `scan_enable=0`, the chain captures the current `capture_i` vector.
- When `scan_mode=1` and `scan_enable=1`, the chain shifts left and inserts `scan_in` at bit 0.
- `scan_out` is the current most significant bit.

## Captured OMM_CPU Signals

`chip_core` packs a 128-bit capture vector with useful debug and DFT visibility:

| Bits | Contents |
|---:|---|
| `4:0` | Reserved/zero in the current active RTL. |
| `5` | memory ready |
| `6` | cores enabled |
| `7` | CPU reset released |
| `8` | PicoRV32 trap |
| `11:9` | CPU memory valid/instruction/ready |
| `43:12` | CPU memory address |
| `75:44` | CPU write data |
| `79:76` | CPU write strobes |
| `83:80` | pass-through and flush handshakes |
| `90:84` | cache, bus, snoop, and receive-busy status |
| `92:91` | serialized request input/output |
| `101:93` | serialized input lanes |
| `110:102` | serialized output lanes |
| `118:111` | GPIO input pins |
| `126:119` | GPIO output pins |
| `127` | scan mode |

## Clocking Interaction

The current `OMM_CPU` checkout shifts and captures the scan chain from the same pad-derived clock used by the rest of `chip_core`. Older DLL-bypass notes do not apply to the active RTL tree.

## OMM Status

`OMM/chip_core.sv` currently exposes:

| Signal | Current mapping |
|---|---|
| `dft_in` | `bidir[42]` |
| `dft_out` | `bidir[4]` |

The current behavior is a direct loopback from `dft_in` to `dft_out`. A real scan chain has not been integrated into `OMM`.

## Verification

Use:

```bash
cd OMM_CPU
make test-chip-top
```

The checked-in top-level cocotb testbench includes scan shift and capture-path tests through the pad interface.
