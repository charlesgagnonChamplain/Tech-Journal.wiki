# General Notes

## Scenario
* Company has a 3 Story Office Building
* Workers from Engineering, Marketing, and Accounting are spread across all 
3 floors 
* For security reasons, Engineering, Marketing, and Accounting each require 
their own network.
* This could be a problem if you needed a switch for each network on every 
floor...

## Definition of VLANs
* A group of devices on one or more LANs that are configured 
to communicate as if they were attached to the same wire, 
* When in fact, they are located on a number of different LAN 
segments. 
* Because VLANs are based on logical instead of physical 
connections, they are extremely flexible.

## VLANs
* VLANs define broadcast domains in a Layer 2 network. 
* A broadcast domain is the set of all devices that will receive broadcast 
frames originating from any device within the set. 
* Broadcast domains are typically bounded by routers because routers do not 
forward broadcast frames.

## Layer 3
* Traffic cannot pass directly to another VLAN (between broadcast 
domains) within the switch or between two switches. To interconnect two 
different VLANs, you must use routers or Layer 3 switches.
* VLANs are often associated with IP subnetworks. For example, all of the end 
stations in a particular IP subnet belong to the same VLAN. Traffic between 
VLANs must be routed.

## Switches
* When using VLANs, switchports need to be configured/defined for the 
appropriate VLAN
•*Two types of port configurations:
  * Access: An access port is for end-devices. Can only be assigned a single VLAN
  * Trunk: Trunk ports carry multiple VLANs and are used to connect switches. Allows for the VLANs to span across multiple switches.
* Trunk ports “tag” the packets with the VLAN id #
* The VLAN id #’s must be consistent across switches.