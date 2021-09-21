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
* Switches store MAC address and Port information in a table
* Different Names for table
  * CAM Table
  * MAC Table
  * Lookup table
* Learn addresses by watching packets
* When switch is first turned on, it acts like a hub until table is built.
* When switches don’t know a MAC it will “flood” out all ports (like a hub)
[Switch VS Hub]("C:\Users\charl\OneDrive\Pictures\switchvshub.PNG" "Switch vs Hub PDF")