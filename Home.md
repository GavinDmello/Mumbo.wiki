# Mumbo
A fast key value store written and scaled in `Golang`. This will have in memory and persistence.

### Operations
The key value store will have an engine to process the data. The engine should be pluggable to any tcp server making the core very flexible. The engine should have the follwing functionality as of now. The data will stored in go dictionaries. I have yet to define a format for disk storage.

* GET
* SET
* LISTGET
* LISTPUSH
* LISTREMOVE

All the operations will be done on a key-value basis. 

### Protocol
The  client server communications will be done based on custom protocol. The client will first serialize the data to be sent in json and then msgpack and the server will do the same. The client must also send a checksum which will help the server identify if the bytes have been modified during the transfer of the same.

### Architecture
Each instance should be able to talk other instances if configure in a cluster. The communication will be based on RPC calls and we'll be using RAFT for the same.