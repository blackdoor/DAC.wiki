##Summary
A non-node address is an overlay address for which there is definitely not a node associated.

Currently several types of non-node addresses exist:
* An address with all 0 bits
* An address with all 1 bits
* An L3Address with any port out of the IP addresses listed here: http://en.wikipedia.org/wiki/Reserved_IP_addresses. 

The address to use to most clearly indicate that the caller is not a node is an L3Address with an ipv6 address containing all 0 bits and port 0.  These addresses should never be stored in a node's address table.