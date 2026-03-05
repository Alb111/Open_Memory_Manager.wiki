# Boot Controller
Manages the automated transfer of program data from external Flash memory into the system’s internal SRAM during the initial boot-up sequence.

## Interface:

### SPI Flash Interface:

* `spi_sck_o`: Serial clock output.
* `spi_mosi_o`: Serial data output (Commands/Addresses).
* `spi_miso_i`: Serial data input (Flash data).
* `flash_csb_o`: Active-low chip select.

### Memory Controller Interface:
* `sram_wr_en_o`: Write enable pulse for a 32-bit word.
* `sram_addr_o`: Target memory address.
* `sram_data_o`: 32-bit assembled data word.

### System Control:
* `cores_en_o`: Global enable for CPU cores (active high).
* `boot_done_o`: Handover signal and Mux selector.

## Boot Sequence Interaction:
**Initialization:** `reset_i` is de-asserted (provided pass_thru_en_i is low). The FSM pulls `flash_csb_o` low to select the Flash chip and keeps `cores_en_o` low to freeze CPU execution.

**Command Phase:** The controller sends the Read Command (0x03) followed by three 8-bit address bytes (0x000000) through the SPI engine.

**Data Retrieval:**
* The SPI engine fetches 8-bit packets from Flash.
* The Boot FSM collects these into a 32-bit word_buffer.
* Assembly follows Little-Endian order: Byte 0 (bits 7:0) to Byte 3 (bits 31:24).

**Memory Write:**
* Once a full 32-bit word is ready, `sram_wr_en_o` pulses for one cycle.
* The data is driven directly to the Memory Controller via a dedicated mux, which will then write the data to the SRAM.

**Completion:**
* The sequence repeats until `BOOT_SIZE` is reached.
* `flash_csb_o` returns high, `boot_done_o` goes high, and `cores_en_o` activates the CPU cores.