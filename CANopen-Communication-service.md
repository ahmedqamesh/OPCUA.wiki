# *SDO CANopen Communication service*
The SDO services are used to access/change values in the object dictionary of a CANopen device. The *SDO* services utilize a "client/server" behavior where it can access/change values in the object dictionary of a CANopen device.
For this reason the following settings in our CAN message will be considered
<p align="center"><img src="https://github.com/ahmedqamesh/AnagateCAN/blob/master/images/CANopen-SDO.png" width="700" title=""></p>
*Example(1)*: Read message by client node (Our *Controller*) from a server node (Our *FPGA* with *Node-ID =8*).
The SDO 'receive' CAN frame looks as below<p align="center"><img src="https://github.com/ahmedqamesh/AnagateCAN/blob/master/images/SDOmessage.png" width="700" title=""></p>*COB-ID* = 608 reflects the use of an ‘SDO receive’ (COB-ID = 600 + 8).
*CCS* (client command specifier) is the transfer type (e.g. 1: Download, 2: Upload)
*n* is the #bytes in data bytes 4-7 that do not contain data (valid if e & s are set)
## If set, *e* indicates an “expedited transfer” (all data is in a single CAN frame)
## If set, *s* indicates that data size is shown in n
*Index* (16 bits) and *subindex* (8 bits) reflect the OD address to be accessed
Finally, bytes 4-7 contains the data to be downloaded to node 8.