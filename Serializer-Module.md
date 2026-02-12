### Interface:
#### Data Interface
Transmitting:
- tvalid_i
- tdata_i
- tready_o
- tmsg_type/tmsg_len
Receiving:
- rready_i
- rdata_o
- rvalid_o
#### Serial Interface
- en_o
- serial_o
- en_i
- serial_i
### Transmission Types
Allows you to send messages of different lengths by assigning message lengths to message types encoded in binary. These lengths must be set as parameters (verilog not python model)
### Transmission Interaction:
Transmissions start from the LSB and end at the MSB of the tdata_i bus

1. tvaild_i goes high and tready_o is high, indicating the data inputs are valid and ready to be sent
	- Shift register inputs lock
	- en_o goes high
	- tready_o goes low
	- serial_o sends the first bit indicated by tmsg_type
	- transmission state moves to "sending"
2. en_o stays high for the length of the transmission
	- sending one bit every cycle
	- tready_o stays low
3. en_o goes low one cycle after the last bit gets sent
	- tready_o goes high
	- shift register unlocks becoming transparent to tdata_i
### Receiving Interaction:
MSB stored in the first registers of the shift register meaning the metadata will always be in the same place

1. en_i goes high, indicating a message is being sent
	- Shift register starts shifting collecting message
	- rvalid_o is low
2. en_i goes low, the cycle after last bit sent
	- Shift register locks
	- rvalid_o goes high
3. rready_i goes high and rvaild_o is high
	- rvalid_o goes low