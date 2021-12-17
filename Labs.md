## 9/3/21 Lab 1-1
* In this lab we tested simple network connectivity using common command-line tools like [[ping]], [[tracert]], and [[nslookup]].  Introduced concepts of IP addresses and hostnames.
  * To open the command prompt on windows, in the search toolbar, search for ‘cmd’ and open the command prompt
* Troubleshooting
  * Cannot ping to another machine if one is using WiFi and the other is on ethernet

## 9/7/21 Lab 2-1
* Register for Cisco Network Academy account, deploy network devices in Packet Tracer, and cable network devices together in Packet Tracer.
  * To deploy workstations, look to the bottom left of the Packet Tracer and drag either workstations which is the PC logo, or switches which  in network devices in the row below.
  * To connect the devices with cables, select the lightning bolt in the bottom left menu. Use copper straight-through to link a device to a switch and to link a switch to a switch, use copper cross-over. Select FastEthernet() for the PC and FastEthernet0/'x' for the switch.
  * To access the command prompt of a device, click on the device, go to desktop, and select the command prompt.
* Troubleshooting
  * If you use the wrong ports for wiring, simply use the lightning wire and it will auto-assign the correct ports to each piece of hardware

## 9/10/21 Lab 2-2
* In this lab, students will observe traffic in a simple LAN: Understand the role of MAC addresses in LAN communication, Observe ARP communication, and Introduce basic features of Wireshark and traffic analysis.
  * A media access control (MAC) address is a unique identifier assigned to a network interface controller for use as a network address in communications within a network segment.
    * The Block ID is the first six characters of a MAC address. The Device ID is the remaining six characters. The Block ID is unique to the manufacturer.
  * Open a Command Prompt -> type [[ipconfig]] /all and press Enter-> The Physical Address is the MAC address.
  * Wireshark is a packet sniffer and analysis tool. It captures network traffic on the local network and stores that data for offline analysis. To use, you start and stop a recording of the network and it displays all the packets that are being transported.
  * To find a specific protocol, there is a filter bar towards the top that you can type in to search.
* Troubleshooting
  * The message of the packet in Wireshark is in the actual window when looking at the packet's last column, then inspecting the packet, you can find the source and destination addresses

## 9/12/21 Lab 3-1
* Observe Address Resolution Protocol operations and draw conclusions on how Layer 2 (MAC) and Layer 3 (IP) addresses interoperate.
  * Use 'arp -d' to delete previous arp caches as well as start the ARP packet tracking. You will need administrator mode on the terminal
  * To access admin terminal, use the shortcuts Windows + R, then Shift+Ctrl+Enter.
* Troubleshooting
  * Just because the packet failed to reach the other computer, you can still gather data from it

## 9/20/21 Lab 4-1
* Configure and observe a simple routed network. Observe the Layer 2 header changes as a packet crosses a router. Recognize the role of the default gateway.
  * To set the gateway address on a workstation in packet tracer, you click on the machine, go to config, and in global settings, you can type in the default gateway.
  * To set the IP and subnet mask, click on the machine, go to desktop, and then change everything in IP Config.
  * To enter a simulation, press the simulation button in the bottom right. When pinging or using commands use the step-forward button towards the bottom.
  * To filter the packet types, click show all/none and then edit the list to add what types you want to see.
* Troubleshooting
  * The default gateway should take the first slot in the network IP, and then the systems follow after

## 9/20/21 Lab 4-2
* To become familiar with Cisco's network emulator tool - Packet Tracer. To gain some more exposure to Address Resolution Protocol and Ethernet and develop a deeper understanding of the relationship between these two protocols.
  * To use the CLI of a switch, open it's menu and tab to CLI. Then press return and type 'enable' to enter admin mode. Using 'exit' when the directory is 'Switch (config)#' will return to basic admin mode of 'Switch>'
* Troubleshooting
  * Always make sure the switch has enough ports for all the systems (4 in this lab)

## 9/20/21 Lab 4-3
* Build and observe a Simple Network with 2 Networks, Observe the role of the router, and Identify the impact of each networks as it's own Broadcast Domain.
  * To use simulation mode, use the button in the bottom right hand corner
  * When pinging or doing processes, time will only progress when you use the fast forward or play button at the bottom of the simulation mode
  * You can filter for packet types using the show all/none and then edit the ones you want to see
  * To save configurations for routers, go to the router, config, and then save the NVRAM 
  * To turn off a router, go to the physical tab, scroll to the right, and click the physical on/off button
* Troubleshooting
  * Go from the top down when assigning addresses by starting with the router, be sure to turn on the ports as well as the router

## 9/28/21 Lab 5-1
* Configure and observe a simple routed network. Configure a network, Observe the Layer 2 header changes as a packet crosses a router, and Recognize the role of the default gateway
  * To connect to a router, assign the port IP addresses, then connect a machine to it using the lightning cable. Then, make sure the router and ports are all on.
* Troubleshooting
  * Router IP addresses for each port should be the same as the default gateway for each machine then the IP addresses of the machines should match the network that they are on by keeping the 3rd number in the IP the same for a single network, but changing the 4th
    * **EX: use 192.168.1.1 for the first network router port IP and default gateway, then 192.168.1.10, ...1.11, ...1.12 for machines AND THEN replace all the 1's with 2's for the second network)**

## 10/8/21 Lab 6-2
* We will use Packet Tracer to Model our /26 networks from scratch (no starter file).  We will introduce how to add a new module to your router as well as use both serial links and RIP to allow routers to communicate their routes with one another
* To send a PDU, go to the toolbar and click on the letter. Then click on the source machine and then the destination machine
* Use the Simulation Tool to troubleshoot where the packet was dropped
* To use the Serial DCE wire, you need serial ports on your routers
  * From there, you need to add an IP Address to the ports, mainly by subnetting the network to give you IPs to work with.
  * To subnet, the IPs should be 2 apart from each other. EX: Network Address is 33, so first serial port is 34 and last is 36
* Troubleshooting
  * The Gateway is the increment + 1 so for a /26 network where the increment is 64, the gateway would be 65 for the next network
  * The first and last IPs are reserved for the network and broadcast address, so always skip the first IP when subnetting to find the first useable IP
  * If there is a clash of IPs where another is being used, check the subnet mask to see if they are all consistent and then look at each device in the network

## 10/15/21 Lab 7-1
* Create two networks and link them using subnetting
* The most difficult part was linking the two networks to communicate with each other. Each router was successful with pings within it, but it took a while to figure out what was wrong before the two routers could ping each other
* Learned how subnetting increments work with binary and how to allocate a certain number of bits for the hosts given
  * EX: requires 612 hosts, you need a max of 1024 because 512 is too small, therefore a /22
* Troubleshooting
  * The first useable host is the network address + 2 if a router is used, otherwise it is just + 1 since there is no gateway
  * Use the sticky notes to write down the subnetting addresses for each subnetwork; easier to troubleshoot problems
  * Need to enable RIP
    * Go to the CLI in the router
    * Type 'enter', then 'configure terminal', then 'router rip', and then 'version 2'
    * Finally type 'network ...' for every network (enter the default gateway for each) on the router which can be viewed by hovering over the router

## 10/31/21 Lab 9-1
* Observe and reflect the implications of internetworking when connecting multiple routers
* The routers start without having the ability to communicate with each other
* To fix this, we use static routing
  * Go to CLI, press enter, type enable, then type config terminal
  * Type 'ip route' followed by the network address of the other network that the router is connected to, its subnet mask, and the serial port IP network address
* Use 'show ip route' to look at a routing table of all the networks the router can reach
* Troubleshooting
  * Read documentation for routing IPs

## 10/31/21 Lab 9-2
* Configure two routers and multiple subnets using static routes.
* Set up a subnetting table with multiple networks
* Set up ip routing like in Lab 9-1
* Troubleshooting
  * Nothing will work unless 'ip route' is used
  * ip route always has the Network IP (ending in X.X.X.0 most likely) as the first parameter

## 11/1/21 Lab 9-3
* Enable and observe RIPv2 on a router
* To start enabling RIP, go to the router's CLI
  * Press enter, type enable, then type config terminal, router rip, version 2
  * Format for adding a network is 'network _networkAddress_'
* After this is set up, RIP packets will be traversing the network automatically
* Troubleshooting
  * Don't forget to add 'enable' before typing anything in the CLI in order to get to 'Router#  '
  * In the CLI, you may have to use 'exit' multiple times to go backwards in directories

## 11/9/21 Lab 11-1
* To add VLANs, go to the switch that the PCs are connected to, then Config, and find VLAN database
  * Each VLAN needs a name and a number associated with it
  * Then you need to configure each of the ports on the switch to it's associated VLAN using Access
  * Finally, configure the Gigabyte port by changing it to Trunk and selecting all (or just the VLANs you created) of the VLANs
* Troubleshooting  
  * You need to create the VLANs on all switches that are using the VLANs
  * They cannot ping each other just yet

## 11/9/21 Lab 11-2
* To get them to communicate between each other, go to one of the switches and select the next open port and change it to Trunk
* Then in the CLI, enter the following:
  * config terminal
  * interface FastEthernet0/x
  * switchport trunk native vlan 10
  * switchport nonegotiate
  * exit
* Troubleshooting
  * Make sure you are in the ports menu in the CLI before entering any commands
  * Each FastEthernet port connected to the machines should have their own VLAN, whereas the switch's Gigabyte ethernet port should have all selected and be under "trunk"

# Definitions
* [[ip address]]

# Commands
* [[ping]]
* [[tracert]]
* [[nslookup]]
* [[ipconfig]]