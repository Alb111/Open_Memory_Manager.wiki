# Serializer Module

The serializer blocks move decoded cache/directory messages over a narrow interposer-style interface. The current parameterization uses 9 transmit pins and 9 receive pins in both `OMM` and `OMM_CPU`.

## Building Blocks

| Module | Repository paths | Purpose |
|---|---|---|
| `tserializer` | `src/interposer_interface/tserializer.sv` | Converts a parallel message into a bit stream over `NUM_PINS` lanes. |
| `rserializer` | `src/interposer_interface/rserializer.sv` | Reconstructs a received bit stream into a parallel message. |
| `cache_interface` | both repos | Cache-side packet encoder/decoder around the serializers. |
| `directory_interface` | `OMM` | Directory-side packet encoder/decoder around the serializers. |
| `lossy_pipe_stage` | both repos | Test/helper pipe stage for modeling or staging serialized traffic. |

## Generic Data Interface

Transmit side:

| Signal | Meaning |
|---|---|
| `valid_i` / `tvalid_i` | Parallel input message is valid. |
| `data_in` / `tdata_i` | Parallel message payload. |
| `msg_type` / `tmsg_type` | Selects the configured message length. |
| `ready_o` / `tready_o` | Serializer can accept a new message. |
| `req_o` / `en_o` | Serialized transfer is active. |
| `serial_o` | Serialized output lanes. |

Receive side:

| Signal | Meaning |
|---|---|
| `req_i` / `en_i` | Incoming serialized transfer is active. |
| `serial_i` | Serialized input lanes. |
| `valid_o` / `rvalid_o` | Reconstructed parallel message is valid. |
| `data_o` / `rdata_o` | Reconstructed payload. |
| `ready_i` / `rready_i` | Consumer has accepted the received message. |

Signal names vary slightly by wrapper, but the handshake is the same: valid/ready for parallel packets and request/serial lanes for the wire-side transfer.

## Message Lengths

The serializer supports multiple fixed message lengths selected by message type. The current `OMM/chip_core` smoke instance uses:

| Message type | Length |
|---:|---:|
| `0` | 4 bits |
| `1` | 12 bits |
| `2` | 36 bits |
| `3` | 68 bits |

The cache and directory interface wrappers map these raw serializer payloads to coherence packet types.

## Transfer Behavior

1. When the transmit side sees `valid_i` and `ready_o`, it captures the payload and message type.
2. `req_o` asserts while bits are shifted over the configured lane group.
3. `ready_o` deasserts during the active transfer.
4. The receive side shifts incoming bits while `req_i` is high.
5. When `req_i` drops, the receive side presents `valid_o` until the consumer asserts `ready_i`.

## Current Integration

- `OMM_CPU` exposes the cache-side serialized link on `bidir[2:21]`.
- `OMM` instantiates two directory-side interfaces for cache 0 and cache 1.
- The final multi-chip or multi-die connection between `OMM_CPU` endpoints and the `OMM` directory chip is still an integration target.
