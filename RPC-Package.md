##Summary
This package contains classes for building and validating the different types of RPC calls, which include GET, LOOKUP, PING, PUT, and SHUTDOWN. 

Every RPC must include 5 required fields: call name, source overlay address, source ip address, source port, destination overlay address and extensions. 

##Rpc Structures
[RPC Structures](https://docs.google.com/document/d/1Hjn4tt3zIhyc36k6Gvt_-l6hctIU6qTBuzfO0nD7_f8/edit)

##Classes:

- RPCBuilder
- RPCException
- RPCValidator
- Rpc
    * PingRpc
    * LookupRpc
    * ShutdownRpc
    * PutRpc
    * GetRpc
- JSONRPCResult
    * ValueResult
    * TableResult
    * IndexResult
    * PongResult
    * NakResult
    * AckResponse
- RpcResponse
    * ResultRpcResponse




