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
* Example: 255.255.255.0 includes 1 subnet
* For slash notation, add up the 1's in binary in the subnet mask

## Subnetting
* Take digits from the host portion of the network IP and turn then reserve them for subnets
  * We take n amount of digits for the equation 2^n = number of subnets wanted
  * Then with the different combinations of 1's and 0's, those will be the new subnets for your IP
  * Every increment is 255/n where n is the number of subnets
* Since you can't use all 1's because of the broadcast IP or all 0's
* Host range is from all 0's to the last spot with a 1 all the way to 
  * Min: 0 0 0 0 0 0 0 1 = 1
  * Max: 1 1 1 1 1 1 1 0 = 254
* For the network address, bring down the 0's in the subnet mask
* Broadcast IP Address is the last IP in the range of the subnet
  * If there are 4 subnets, there are increments of 64, so for the 2nd subnet, the broadcast IP will end in 127 since the 3rd subnet starts at 128
* First IP address is the subnet ID + 1
* Last IP address is the Broadcast IP - 1

## Subnet Mask Example #1
* Network Address: 192.170.3.0/24
* We want 8 subnets
  * 2^x = 8
  * x = 3
* Take 3 bits from our host to go from 1 1 1 1 1 1 1 1 (8) to 1 1 1 1 1 (5)
  * 2^5(remaining bits) = 32 remaining hosts
* Add the x value for subnets to the /24 to get /27 to make the new subnet mask of 192.170.3.0/27

## Subnet Mask Example #2 - For IP 192.168.3.111
* The binary representation of your IP Address
  * 11000000.10101000.00000011.01101111
* The binary representation of your Network Mask
  * 11111111.11111111.11111111.00000000
* The CIDR/Slash Representation of your Network Mask
  * 192.168.3.111/24
* The Network ID
  * 192.168.3
* The Host ID
  * 111
* The First Usable Host IP in your Network
  * 192.168.3.1
* The Last Usable Host IP in your Network
  * 192.168.3.254
* The Broadcast IP
  * 192.168.3.255