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

Typically, we want to have different types of client/server messages. For example, for a key-value store, a client can issue GET or PUT operations. To include more than one type of client/server message, we can use `oneof` type. For example, consider the following description: 
```
message GetMessage {
	string key = 1; 
}

message PutMessage {
	string key = 1; 
	bytes value =2;
}

message ClientMessage {
	oneof message_type {
		GetMessage get_message = 1;
		PutMessage put_message =2;
	}
}
```

In the above description, we have defined two types of messages namely `GetMessage` and `PutMessage`. Then, we have defined `ClientMessage` to be either a `GetMessage` or `PutMessage`. Similarly, we can define `ClientReply`, and ServerMessage. For example, consider the following example: 

```
message GetReply {
	bytes value = 1;
}

message PutReply {
	int64 ut = 1;
	int32 sr = 2;
}


message ClientReply {
	bool status = 1; 
	oneof message_type {
		GetReply get_reply = 2;
		PutReply put_reply = 3;
	}
}

message ReplicateMessage {
	string key = 1; 
	Record rec = 2; 
}

message ServerMessage {
	ReplicateMessage replicate_message = 1; 
}
```

<img src="https://www.youtube.com/yt/about/media/images/brand-resources/icons/YouTube_icon_full-color.svg" width="50">
You can watch a tutorial on writing metadata for DKVF on YouTube: 

[Implementing an eventually consistent distributed key-value store using DKVF (Metadata)](https://www.youtube.com/watch?v=MFJQzsJkwfc&list=PLErtSVEHsnBJvoQQI6iqGn61oNrUVVuST&index=1)

# Record Comparator 

With DKVF, we can create single/multi-version key-value stores. In case of multi-version key-value stores, we need to specify an order for the versions assigned to a key. To do that, we need to implement a class with name "`RecordComparator`" in `edu.msu.cse.dkvf.comparator` package. This class must implement `Comparator<byte[]>` interface. As all classes, the implements `Comparator` interface, our RecordComparator class must override `compare (byte[] o1, byte[] o2)` function. If the `o1` is more recent than `o2` the function must return 1. Otherwise, it must return 1. 

For example, consider the `Record `that we defined above. imagine we want to order our records based on their timestamps. Specifically, a version is more recent, if it is timestamp is higher than another version. If two timestamps are equal, the version with higher replica ID is considered as the more recent version. To define such policy for DKVF, we can write the following `RecordComparator` class: 

```Java
public class RecordComparator implements Comparator<byte[]>, java.io.Serializable {

	@Override
	public int compare(byte[] o1, byte[] o2) {
		
		try {
			Record record1 = Record.parseFrom(o1);
			Record record2 = Record.parseFrom(o2);
			
			if (record1.getUt() > record2.getUt() || 
					(record1.getUt() == record2.getUt() && record1.getSr() > record2.getSr()))
				return -1;
			
			
		} catch (InvalidProtocolBufferException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		return 1;
	}
	

}
```
<img src="https://www.youtube.com/yt/about/media/images/brand-resources/icons/YouTube_icon_full-color.svg" width="50">
You can watch a tutorial on writing record comparator for DKVF on YouTube: 

[Implementing an eventually consistent distributed key-value store using DKVF (Comparator)](https://www.youtube.com/watch?v=mo5Q7QbGh7U&index=2&list=PLErtSVEHsnBJvoQQI6iqGn61oNrUVVuST)


# Server-side

To implement the server-side of our key-value store, we need to create a class that extends `DKVFServer` abstract class. To extend `DKVFServer`, we have to call its constructor in the subclass constructor and override two methods `handleClientMessage` and `handleServerMessage`. 

The protocol designer does not need to be involved in managing the clients. Instead, he/she only needs to write the body of `handleClientMessage` to handle client messages. This function will be invoked by the framework upon receiving a new client message. An object of `ClientMessageAgent` is passed to `handleClientMessage`. `ClientMessageAgent` provides two following methods that let protocol designer conveniently obtains the client message, and sends the reply: 
* `getClientMessage`: returns an object of `ClientMessage` class defined in our `.proto`. 
* `sendReply`: receives an object of `ClientReply` class defined in the `.proto` file, and sends it to the client. 

Let's see an example: In the following piece of code, we have overridden the `handleClientMessage`. This function, first we check the type of the client message. Specifically, we check is it either a GET or PUT message. If it is a GET message, we call the `handleGetMessage` function. Note that `handleGetMessage` is not part of `DKVFServer`. 

```java
public void handleClientMessage(ClientMessageAgent cma) {
	if (cma.getClientMessage().hasGetMessage()) {
		handleGetMessage(cma);
	} else if (cma.getClientMessage().hasPutMessage()) {
		handlePutMessage(cma);
	}	
}
```
Now, let's see the body of `handleGetMessage`: In this function, we first obtain the `GetMessage` object from the `ClientMessage` object that is in turn obtained from the `ClientMessageAgent` object. Next, we call the read function of the `DKVFServer` to read the requested key by the client. If we successfully, obtained the value of the key, we create a client reply containing the value. Otherwise, we create a client reply that informs the client about the failure. Finally, we easily call `sendReply` message to send the reply to the client. 
```java
private void handleGetMessage(ClientMessageAgent cma) {
GetMessage gm = cma.getClientMessage().getGetMessage(); 
	List<Record> result = new ArrayList<>(); 
	StorageStatus ss = read (gm.getKey(), p -> {return true;}, result); 
	ClientReply cr = null; 
	
	if (ss == StorageStatus.SUCCESS){
		Record rec = result.get(0);
		cr = ClientReply.newBuilder().setStatus(true).setGetReply(
				GetReply.newBuilder().setValue(rec.getValue())).build();
	} else {
		cr = ClientReply.newBuilder().setStatus(false).build();
	}
	cma.sendReply(cr);
}
```
After implementing the server-side class, we can instantiate an object from it, and run the server-side by calling it `runAll` function.The server will run and listen on the port specfied in the given cofig file: 
```Java
public class MainClass {
	public static void main(String args[]) {
		ConfigReader cnfReader = new ConfigReader(args[0]);
		EventualServer ss = new EventualServer(cnfReader);
		ss.runAll();
	}
}
```


<img src="https://www.youtube.com/yt/about/media/images/brand-resources/icons/YouTube_icon_full-color.svg" width="50">
You can watch a tutorial on writing the server-side of a protocol with DKVF on YouTube: 

[Implementing an eventually consistent distributed key-value store using DKVF (Server-side)](https://www.youtube.com/watch?v=OTLMITj2tC4&list=PLErtSVEHsnBJvoQQI6iqGn61oNrUVVuST&index=3)

# Client-side
To implement the client-side of our key-value store, we need to create a class that extends `DKVFClient` abstract class. To extend DKVFServer, we have to call its constructor in the subclass constructor and override two methods `put` and `get`.

Client-side of a protocol is, in fact, the API that the protocol designer provides for the application developer. The application developer can call `put` function of the client-side to write a new value for a key. This function receives a string for the key and a byte array for the value. If the operation is successful it must return `true`, otherwise, it must return `false`. 

Let's see an example: in the following code, we first create a `PutMessage` object by the key and value received from the application developer. Next, we create a `ClientMessage` object and send it to the partition hosting the key. To find the hosting partition we call `findPartition` function that uses distribution by hashing policy. If the send is successful, we read the result from the server. If the server returns `true`, we also return `true` in the `put` function indicating that the put operation was successful. Otherwise, we return `false`. We can use `protocolLogger` to write log messages. 
```java
public boolean put(String key, byte[] value) {
	PutMessage pm = PutMessage.newBuilder().setKey(key).setValue(ByteString.copyFrom(value)).build();
	ClientMessage cm = ClientMessage.newBuilder().setPutMessage(pm).build();
	int partition = findPartition (key);
	String serverId = dcId + "_" + partition; 
	if (sendToServer(serverId, cm) == NetworkStatus.FAILURE)
		return false; 
	ClientReply cr = readFromServer(serverId); 
	if (cr != null && cr.getStatus())
		return true; 
	protocolLOGGER.severe("Server could not put the key= " + key);
	return false;
}

private int findPartition (String key){
	long hash;
	try {
		hash = Utils.getMd5HashLong(key);
		return (int)(hash%numOfPartitions);
	} catch (NoSuchAlgorithmException e) {
		protocolLOGGER.severe("Exception in hashing");
	}
	return 0;
}

```

Similarly, we can override the `get` method: 

```java
public byte[] get(String key) {
	GetMessage gm = GetMessage.newBuilder().setKey(key).build();
	ClientMessage cm = ClientMessage.newBuilder().setGetMessage(gm).build();
	int partition = findPartition(key);
	String serverId = dcId + "_"+ partition; 
	if (sendToServer(serverId, cm) == NetworkStatus.FAILURE)
		return null; 
	ClientReply cr = readFromServer(serverId);
	if (cr != null && cr.getStatus())
		return cr.getGetReply().getValue().toByteArray();
	//log
	return null;
}
```

<img src="https://www.youtube.com/yt/about/media/images/brand-resources/icons/YouTube_icon_full-color.svg" width="50">
You can watch a tutorial on writing the server-side of a protocol with DKVF on YouTube: 

[Implementing an eventually consistent distributed key-value store using DKVF (Client-side)](https://www.youtube.com/watch?v=YDycnb0hUH0&list=PLErtSVEHsnBJvoQQI6iqGn61oNrUVVuST&index=5)