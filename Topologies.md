# General Notes

There are some common acronyms used to broadly define “types of networks”:
* WAN - Wide Area Network (Country/Continent)
* MAN - Metropolitan Area Network (City)
* LAN - Local Area Network (Room/Building)
* PAN - Personal Area Network (Around a person)
* etc.

## LANs
* A LAN is a computer network that interconnects computers within a limited area such as a residence, school, laboratory, university campus or office building.
* In contrast, a wide area network (WAN): typically covers a larger geographic distance and also generally involves leased telecommunication circuits

The two most common technologies used on modern LANs are:
* Ethernet: Protocol and standards used for “wired” communications
* Wi-Fi: Protocol and standards used for “wireless” communications

## Topology Types
Bus Topology
* Common in original Ethernet networks that used coaxial cable
* The cable would string one device to the next
* Pros: Simple, Used less cable
* Cons: Break in cable... Whole network is down!

![](https://www.computerhope.com/jargon/b/bustopol.gif)

Ring Topology
* Not commonly used on traditional LANs
* May be found in factories and other specialized networks
* Pros: Every system gets their turn! No collisions and predictable
* Cons: Many systems are often idle, so... can be inefficient on “bursty” nets

![](https://www.computerhope.com/jargon/r/ring.gif)

Mesh Topology
* Network devices are heavily interconnected
* Pros: Highly Redundant Paths, “Fault Tolerant” - Network stays up if a cable fails
* Cons: Complicated cabling... and lots of it (expensive), Does not “scale” well; Imagine 500 devices!

![](https://www.computerhope.com/jargon/m/mesh.gif)

Star Topology
* Very common in modern LANs
* Pros: Cable break only affects on node! Nodes don’t have to share cable to central device
* Cons: Uses lots of cabling. If central device fails, network is down

![](https://www.computerhope.com/jargon/s/star.gif)



***
Protocols:
* Protocols are rules governing communication between devices or applications 
* A particular set of rules for having a conversation between two computers to convey a specific set of information.

Local area networks (LANs):
* A LAN is a computer network that spans a relatively small area. Most often, a LAN is confined to a single room, building or group of buildings, however, one LAN can be connected to other LANs over any distance.