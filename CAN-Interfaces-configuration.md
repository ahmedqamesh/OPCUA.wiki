# *Kvaser CAN interface configuration*
Assuming that Kvaser CAN interface is already installed, you can check the connection by doing the following
In *Linux*:
## Connect your Kvaser device (e.g "Kvaser Leaf Light v2":https://www.kvaser.com/software/7330130980146/V1_2_189/kvaser_leaf_light_v2_usersguide.pdf)
## Install and load, virtual and PCI drivers<pre><code>sudo make load</code></pre>
## Go to /Installations/linuxcan/canlib/examples<pre><code>cd /Installations/linuxcan/canlib/examples</code></pre>
## List all the possible channels
<pre><code>./listChannels</code></pre>
In *Windows 10*: 
The following "Kvaser Leaf Installation Guide":https://www.kvaser.com/software/7330130980341/V4_1_0/IS_98034_kvaser_leaf_install_guide.pdf explains the first step to look into The Kvaser driver. 
*Note*: If you are using Windows from a Virtual Machine make sure to follow the instructions in"How to Access USB from VirtualBox Guest OS":https://www.linuxbabe.com/virtualbox/access-usb-from-virtualbox-guest-os to enable USB controller from Virtual Machine.
Or Using the Free Bus Monitor Software "Kvaser's CanKing":https://www.kvaser.com/canking/ .
# *AnaGate CAN interface configuration*
Assuming that AnaGate CAN interface is already installed, you can check the connection by doing the following
## Connect your AnaGate CAN Gateway: The device must be supplied via the power plug with a recommended tension from *9* to *24* V.
## Insert the included LAN cable into the plug labelled LAN and connect it either to a hub or switch. 
## The AnaGate CAN Gateway is delivered with the following initial network settings: <pre><code>IP address 192.168.1.254
Address type static
Network mask 255.255.255.0</code></pre>See Chapter 2. Configuration in "AnaGate CAN X4 Manual":http://www.anagate.de/download/Manual-AnaGateCAN-X4-en.pdf . 
*Note*: The PC used for the configuration must be in the 192.168.1.x network. For example, the following Configuration can be used<pre><code>The static IP address 192.168.1.2
the subnet mask 255.255.255.0</code></pre> If necessary the settings of the network interface on the configuration pc has to be changed temporarily.
Setting Up the configuration is a little Tricky:
In *Ubuntu*:
There is a preferred way of setting the static IP address and *DHCP* on Ubuntu Desktop.<p align="center"><img src="https://github.com/ahmedqamesh/MyWorkSpace/blob/master/images/linuxIP.png" width="300" title=""></p>Click on top right network icon and select settings corresponding to the network interface you wish to assign with the static IP address.<p align="center"><img src="https://github.com/ahmedqamesh/MyWorkSpace/blob/master/images/linuxconnect.png" width="300" title=""></p>First make sure that the Ethernet connection is set to Automatic (*DHCP*).<p align="center"><img src="https://github.com/ahmedqamesh/MyWorkSpace/blob/master/images/EthernetConnection.png" width="300" title=""></p>With Dynamic Host Configuration Protocol (*DHCP*) it is easy to supply IP addresses to any host on the internal network as shown:<p align="center"><img src="https://github.com/ahmedqamesh/MyWorkSpace/blob/master/images/AnagateDHCP.png" width="300" title="">
</p>Second: The *Anagate* network is set to <pre><code>IP address 192.168.1.254
Netmask 255.255.255.0</code></pre><p align="center"><img src="https://github.com/ahmedqamesh/MyWorkSpace/blob/master/images/AnagateConnection.png" width="300" title=""></p>
In *Windows 10*:
First make sure that the Ethernet connection is set to Automatic (*DHCP*).
## Go to Start -> Settings->Control Panel >> Network and Internet >> Network and Sharing Centre.
## Choose your "local network then click" *"Properties"*.## Select *"Internet Protocol Version4 (TCP/IPv4)"* then click *"Properties"*.
## Select *"Obtain IP Address" automatically* and *"automatically obtain DNS Address"*.<p align="center"><img src="https://github.com/ahmedqamesh/OPCUA/blob/master/images/DHCPWindows.png" width="400" title=""></p>Second: The *Anagate* network is set to <pre><code>IP address 192.168.1.254
Netmask 255.255.255.0</code>
## Go to Start -> Settings->Control Panel >> Network and Internet >> Network and Sharing Centre.
## Choose your "Anagate network" then right click *"Properties"*.</pre><p align="center"><img 
<p align="center"><img src="https://github.com/ahmedqamesh/OPCUA/blob/master/images/anagateconnectionWindows.png" width="400" title=""></p>
## Select *"Internet Protocol Version4 (TCP/IPv4)"* then click *"Properties"*.
## Select *"Use the following IP Address" automatically* and *"Use the following  DNS Addresses"*.
## Fill the following info <pre><code>IP address 192.168.1.254
Netmask 255.255.255.0</code></pre><p align="center"><img src="https://github.com/ahmedqamesh/OPCUA/blob/master/images/AnagateIpWindows.png" width="300" title=""></p>Now,check the connection using the terminal<pre><code>ping 192.168.1.254</code></pre>Or use a standard browser (Internet Explorer, Firefox, etc.) by using<pre><code>http://192.168.1.254 </code></pre>If there is no communication visit the page "FAQ":http://www.anagate.de/en/support/FAQ.htm