# Labs
* 9/3/21 Lab 1-1.   In this lab we tested simple network connectivity using common command-line tools like [[ping]], [[tracert]], and [[nslookup]].  Introduced concepts of IP addresses and hostnames.
  * To open the command prompt on windows, in the search toolbar, search for ‘cmd’ and open the command prompt

* 9/7/21 Lab 2-1. Register for Cisco Network Academy account, deploy network devices in Packet Tracer, and cable network devices together in Packet Tracer.
  * To deploy workstations, look to the bottom left of the Packet Tracer and drag either workstations which is the PC logo, or switches which  in network devices in the row below.
  * To connect the devices with cables, select the lightning bolt in the bottom left menu. Use copper straight-through to link a device to a switch and to link a switch to a switch, use copper cross-over. Select FastEthernet() for the PC and FastEthernet0/'x' for the switch.
  * To access the command prompt of a device, click on the device, go to desktop, and select the command prompt.

* 9/10/21 Lab 2-2. In this lab, students will observe traffic in a simple LAN: Understand the role of MAC addresses in LAN communication, Observe ARP communication, and Introduce basic features of Wireshark and traffic analysis.
  * A media access control (MAC) address is a unique identifier assigned to a network interface controller for use as a network address in communications within a network segment.
    * The Block ID is the first six characters of a MAC address. The Device ID is the remaining six characters. The Block ID is unique to the manufacturer.
  * Open a Command Prompt -> type [[ipconfig]] /all and press Enter-> The Physical Address is the MAC address.
  * Wireshark is a packet sniffer and analysis tool. It captures network traffic on the local network and stores that data for offline analysis. To use, you start and stop a recording of the network and it displays all the packets that are being transported.
  * To find a specific protocol, there is a filter bar towards the top that you can type in to search.

# Definitions
* [[ip address]] todo

# Commands
* [[ping]]
* [[tracert]]
* [[nslookup]]
* [[ipconfig]]