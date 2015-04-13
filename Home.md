##DH256 
Developers:

Nathan Fischer, CJ Buresch, Anna Kocer, Yuriy Kravtsov, and Cyril van Dyke

Consultants:

Richard Weeks, Dr. Yanping Zhang , Dr. Shawn Bowers

Target Users:

Enterprise Users, Private Parties


##Background
We are living in the Age of Information, and with the growing amount of data available, the secure storage and accessibility of this data is of vital concern.  The accepted standard for peer-to-peer key-value storage is the distributed hash table (DHT) implementation.  Currently, the designs available to us have security flaws impacting both availability and reliability; the security of these networks leaves much room for improvement. 

DH256 is a solution to the privacy threats that are present in existing designs, providing users with more reliable and resistant system. DH256 is the result of a Gonzaga University capstone computer science research project, suggested and led by Nathaniel Fischer.  The protocol, implementation source code and final analysis have been made available for public use under the MIT free software license.

The testing implementation will use socket connections on arbitrary ports, that are not SSH or HTTP ports, to communicate within and outside the Gonzaga WAN. Each Raspberry-Pi in the cluster will host one or more nodes in the network.         

The behavior of the DH256 network is described in the following document:
- [DHTwo5Six](https://github.com/blackdoor/DAC/wiki/DHTwo5Six) 
