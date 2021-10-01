# General Notes

## LAN
* Remember - a LAN allows connections of devices on the same local network
* This means that devices on a LAN can only communicate “NIC-to-NIC” 
* NICs will only pay attention to packets with it’s own MAC address as the Destination MAC•OR - Layer 2 Broadcasts with all FF’s in the Destination MAC

## NICs
* Hubs are “dumb” Layer 1 Devices
* They do not inspect any packet addresses - just send all packets out all ports
* The NICs will accept or discard the packets based on the MAC

## Switches
* Most modern LANs use a “switched star” topology
* In these networks, “switches” connect devices
* Switches are Layer 2 devices - and inspect packets for MAC addresses
* Keep track of which MAC addresses are connected to which physical ports

## Switch Tables
* Switches store MAC address and Port information in a table, NOT IP ADDRESSES
* Different Names for table
  * CAM Table
  * MAC Table
  * Lookup table
* Learn addresses by watching packets
* When switch is first turned on, it acts like a hub until table is built.
* When switches don’t know a MAC it will “flood” out all ports (like a hub)

## Switch VS Hub
* Hubs (Obsolete)
  * Layer 1 Device - examine only the bits
  * Whatever comes in one interface is forwarded out of all other interfaces (except the one that it came on)
  * Half-duplex interfaces - only one device can send or we have a collision
* Switches
  * Layer 2 Device - examine ethernet frames
  * MAC Address Tables - filter or flood ethernet frames
  * Unknown unicast is when the destination MAC Address is not in the switches MAC Address table
  * Full-duplex interfaces - can both send an receive at the same time with no collisions

## ARP and IP Analogy
* I ask you to deliver a package to: 124 Chauncey Street Burlington, VT 05401
* That is like having the IP address - it is unique to a location anywhere in the world - just as an IP is unique to a host on the Internet
  * But if I sent you out the door, could you deliver the packet even though we are in the same zip code?
* So how do you deliver to 124 Chauncey St, 05401? Google Maps? Ask Siri? That is what ARP does.
* It is the equivalent of asking all homes in the 05401 zip code which one is 124 Chauncey St.
* Instead- it uses MAC addresses
* It would be inefficient to ARP Broadcast for the same IP over and over again
* Operating Systems use ARP Cache to store the MAC address of recently resolved IP addresses
* Arp command will show info on the cache

## ARP and Default Gateway
* The systems sends an ARP request to the Default Gateway
* The Layer 2 Header (Source and Destination MAC) are always addressed for direct NIC-to-NIC communication
* So even if the packet is intended for Google, the destination MAC will always be the next NIC •As a packet crosses networks - the Layer 3 Header (IP) stays the same but, the Layer 2 Header (MAC) is re-written as it crosses each router