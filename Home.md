Welcome to the Network-Protocol-Project wiki!


Protocol Document: 
- Using TCP 

Cone ID: 4 bytes - Each transmitter connected to the server gets assigned a unique ID by the server. Negative Value invalid
IP Address: 4 bytes - Destination IP Address 
Packet ID: 4 bytes - Each data packet has a unique packet ID that the server can track via the ACK packet. 
Data length: 4 bytes - Indicates how many bytes there are in the data payload. 
Data Payload: The plain data that has not applied any modulation and coding schemes. The length of the data payload is indicated in the Data length 

Beacon Packet: 
- Cone ID: 4 bytes - Same as the cone ID as defined above
- Identified: 4 bytes - Use a specific negative number to distinguish the IP address in the data packet 



Basic Idea: Using a custom made protocol. Create a client-server interaction. 

