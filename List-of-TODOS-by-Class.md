Preface:

*Line number refers to where the TODO was removed, and is an approximation of the location. Provided there are no changes made without first updating this document.*


###AddressTable
**get()**
- change to get shallow overlay address <line 244>

---

###Node
**buildNode()**
- take out heart beat stuff or maybe add it in, but make it configurable from the default configuration. <line 375>

---

###Updater
**update()**
- probably shouldn't be throwing IOException after updating storage controller, should change in storage controller.<line 238> 

####AddressUpdateThread
**run()**
- if variable seek is false need to somehow determine if RPCexception was somehow not node's fault, else strike node <line 316>

---

###RPCHandler
**handle()**
-  not convinced that JSONExpection handling is needed here anymore <line 105> 
**handlePutRequest()**
-  look at settings and find out how large of a value we are willing to store throw exception if value is over sized <line 168> 

---

###Router
**primitivePut()**
-  use some OOD to associate destination and value. destination might have value in it like an L3Address, or destination can be a Class object that is a sub type of Address, and use that class to build an Oaddr from value. <line 251> 
**iterativeLookup()**
-  rename method <line 514> 
**call()**
-  make make the return match the docs, or make the docs match the actual return <line 537> 

---

###Rpc
**fromJsonString()**
- validate string before building jsonobject <line 84> 

---

###Config
**saveSessionToFile()**
- timestamp savefile or something <line 109> 

---








