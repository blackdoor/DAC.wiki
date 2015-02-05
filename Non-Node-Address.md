A non-node address is an overlay address for which there is definitely not a node associated.
Currently several non-node addresses exist: an address with all 0 bits, an address with all 1 bits, or an L3Address with any port and of the IP addresses listed here: http://en.wikipedia.org/wiki/Reserved_IP_addresses.
These addresses should never be stored in a node's address table.