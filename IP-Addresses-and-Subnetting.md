# General Notes

## Binary
* 128, 64, 32, 16, 8, 4, 2, 1 - To include one of these numbers in the addition, add a 1 to the sequence, otherwise add a 0 when starting from the left highest number
  * 35 = 1 0 0 0 1 1 = 32 + 2 + 1

## Network Addressing
* Remember- Most modern network have two types of addresses
* MAC Addresses: 
  * Layer 2
  * ”burned” into the NIC
  * Used by NIC to “pick up” packets addressed to it
* IP Addresses
  * Layer 3
  * Assigned by Network Admin
  * It is the “Street address and Zipcode” that uniquely identifies a host on the network

## IP Addresses
* 32-bit number – just a string of 32 1’s and 0’s
* Highest value is 255
* Typically displayed as four 8-bit numbers with dots in between 
  * called dotted decimal notation
  * Each 8-bit number is called an octet
* Example including Binary
  * Computer sees:  10000001101010100001001011011100
  * We interpret as dotted decimal:  129.170.18.220

## Network Addressing with IPs
* IP Address includes both the Network ID (zip code) and Host ID (street address)
* Net ID is always at the beginning of the address
* Tricky bit:
  * IP address is always 32 bits but…
  * Net ID can be different lengths – anywhere from 8 to 30 bits.
  * Host ID is whatever is left over
  * Subnet Mask – defines how many bits are in the Net ID

## Addressing Example
* Binary IP Address: 10000001101010100001001011011100 
* Translated to dotted decimal: 129.170.18.220
* Subnet mask is /24 means first 24 bits are Network ID
* So, Network ID is 129.170.18 and the Host ID is 220

## Subnet Mask
* The subnet mask uses 1 and 0 bits to indicate that the corresponding bit of the IP address is either the:
  * network (1) or 
  * the host (0) portion
* Basically, a Subnet Mask indicates how many bits are used for the Network and how many for the Host



## Subnet Mask Example
* Network Address: 192.170.3.0/24
* We want 8 subnets
  * 2^x = 8
  * x = 3
* Take 3 bits from our host to go from 1 1 1 1 1 1 1 1 (8) to 1 1 1 1 1 (5)
  * 2^5(remaining bits) = 32 remaining hosts
* Add the x value for subnets to the /24 to get /27 to make the new subnet mask of 192.170.3.0/27
* Then increment the IP Addresses by the remaining host number - 1 because counting starts at 0