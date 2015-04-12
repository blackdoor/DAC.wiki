##Summary
This package contains classes for building and validating the different types of RPC calls, which include GET, LOOKUP, PING, PUT, and SHUTDOWN.


##RPC Structures
REQUIRED FIELDS
callname: xxxx
source overlay Address: xxxxx
source ip address: xxxxx
source port: xxxxx
destination overlay address: xxxxx
extensions: xxxxx 

PING
	callname: PING (or PONG if a response to PING)
PUT
	callname: PUT
	value: binary of object
GET
	callname: GET
	index: 
		TRUE:
		1 - will return keys in the first bucket
		2 - return keys in the second 
		3 - 
                FALSE:
	        0 - CASE 1: destination overlay address == receiver overlay address
                        return value associated with key. 
		0 - CASE 2: destination overlay address != receiver overlay address
			return as if it were a LOOKUP RPC
LOOKUP
        callname: LOOKUP
        value:
        List of n entries nearest to the destination in ascending order (H-dist)
        List must not include the sending or receiving node address

