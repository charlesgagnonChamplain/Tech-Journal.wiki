# General Notes

## Why Routing?
* Routers are devices that transfer packets between different 
networks
  * IP network uses the Net ID portion of the IP address to identify the specific network
* Having no routers would be like having no Post Offices
* Routers inspect the Layer 3 header of packets
* Makes decisions based on the IP address information in the 
packet

## Switches vs Routers
* Switching is Layer 2
  * Look at Layer 2 headers and monitor the MAC address
  * Switches keep track of MAC addresses and the ports they are on
  *  Will forward packets to the appropriate port based on MAC
* Routing is Layer 3
  * Builds table of Network IDs and the IP of the next router in that direction
  * Inspects packets for NetID of IP address and forwards to next router on the way
  * Does not need to know the whole path- just next router!

## Routing Tables
* At a minimum, router tables need to have:
  * Network Address: The address of a network 
  * Subnet Mask: The subnet mask for that network – so it knows how many bits are in the Net ID
  * Next Hop: IP address of a neighboring router it can send the packet it to to reach the network
  * Interface:  Which of the routers own physical interfaces it can send the packet out of to reach the Next Hop
* May also contain other data like distance (how many hops to the network) and preference if there are more than one entries for same route

## How are Routing Tables Built
* Static:
  * Network admins can type them into the router configuration
  * e.g.: ip route 192.168.4.0 255.255.255.0 192.168.3.2 FA0/1
  * Does not scale well – Imagine having to do that for 100’s of networks on dozens of routers!
* Dynamic:
  * Use protocols so that the routers can send routing table information to 
their neighbors