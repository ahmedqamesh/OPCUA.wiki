# "Anagate CAN x2":http://www.anagate.de/download/Manual-AnaGateCAN-X2-en.pdf Communication:
## CAN Bus:
The connectors *CAN port A* and *CAN port B* includes 4 pole plug to connect the CAN bus [High, -, Low, GND]. While for the Powering of the Anagate controller itself two-pole clamping socket [+24V,GND] can be used to connect an external power supply.
## Gateway connection to PC:
For a direct connection to a PC, the AnaGate CAN Gateway is connected with the Ethernet via RJ45 socket.<p align="center"><img src="https://github.com/ahmedqamesh/AnagateCAN/blob/master/images/AnagateCANDevice.png" width="900" title=""></p>
## Powering:
The AnaGate CAN Gateway must be supplied via the power plug with a recommended tension from 9 to 24 V. Two AC/DC Power Adapters are used ["Alcron  MW 1000 GS":https://nn-electronic.de/stabi.htm (Set to 9V)and "Netzteil stabilisiert MW-9112 GS":https://www.anibis.ch/de/d-handwerk-~-garten-elektrowerkzeuge-~-elektromaterial-akkus-~-batterien--1338/alimentation-r%C3%A9gulateur-intertronic--21700241.aspx (Set to 6V)
<p align="center"><img src="https://github.com/ahmedqamesh/AnagateCAN/blob/master/images/PoweringAnaGate.png" width="300" title=""></p>
## Communication between Nodes
A 9pin VGA IDC connection flat ribbon cable is used for the communication between nodes.<p align="center"><img src="https://github.com/ahmedqamesh/AnagateCAN/blob/master/images/ribbon_cable.png" width="300" title=""></p>
## AnaGate termination resistor 
The termination resistor of the AnaGate is driven by a FET transistor. The resistor itself has *110 Ohm* while the internal resistance of the FET is *10 Ohm* if the FET is activated. So the resulting resistance is *120 Ohm*, as required by the CAN bus.
