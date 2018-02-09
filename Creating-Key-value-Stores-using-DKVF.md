# Metadata

To create necessary Java code for data serialization/deserialization with Protocol Buffers, we have to write a .proto file that defines our structures. DKVF requires the following four message structures: 
* `Record`: Defines the structures of value part of our <key, value> pairs. 
* `ClientMessage`: Defines the structure of the client messages. 
* `ClientReply`: Defines the structure of client reply messages. 
* `ServerMessage`: Defines the structure of server message. 

Each `.proto` for DKVF must use `edu.msu.cse.dkvf.metadata` as the java package, and `Metadata `as the class name.  Thus, we start `.proto` file with: 

```
syntax = "proto3"; 
package Metadata; 
option java_package = "edu.msu.cse.dkvf.metadata"; 
option java_outer_classname = "Metadata"; 
```

Now, we can define our message structures. For example, imagine that we want to store a byte array as the value for our keys, and we also want to store a 64-bit timestamp and a 32-bit replica ID with each key. Thus, the structure of our data is `<key, value, timestamp, replicaID>`. To describe this structure we should define or Record message as follows: 

```
message Record {
	bytes value = 1; 
	int64 ut = 2; 
	int32 sr = 3; 
}
```

# Record Comparator 

# Server-side

To implement the server-side of our key-value store, we need to create a class that extends `DKVFProtocol` abstract class.   

# Client-side



