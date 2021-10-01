# General Notes
## MAC and NIC:
* Networked devices, have an electronic hardware interface to the LAN called a Network Interface Card (NIC)
* The NIC contains a unique network address called the MAC address.
* The MAC address is 6 bytes (48 bits) in length. 
* The address is displayed in 12 hexadecimal digits
   * ex: 33:c4:d8:90:e2:fb
* A MAC address is really a string of 48 1’s and 0’s
* The first 6 hexadecimal codes are used to indicate the vendor of the network interface
* The last 6 hexadecimal values are unique numbers assigned by the vendor


## 3 components to a computers network address:
1. Network ID: First part of IP Address 
    * Think ZIP Code
2. Host ID: Second part of IP Address
    * Think street address
3. MAC Address: Unique to every network adapter
    * Also like a street address

## Wireshark:
* Popular tool for “capturing” network traffic
  * Also called “sniffing”
* Captures all traffic to and from local host
* Will parse packet “headers” and display the info in an organized way
* Can filter results to show specific sessions, protocols, hosts etc.

## IP:
* An IP address is a unique address that identifies a device on the internet or a local network. IP stands for "Internet Protocol," which is the set of rules governing the format of data sent via the internet or local network.
* 32 bits total, first three sections (24 bits) are your Network ID or the number assigned to your network, last section (8 bits) are your unique Host ID assigned to your machine.
* If there is a /x with 'x' being a number, that section is the subnet mask which is a subdivision of the network
* 255th slot of the host ID is reserved for broadcasting

## Protocols:
* Protocols are rules governing communication between devices or applications 
* A particular set of rules for having a conversation between two computers to convey a specific set of information.