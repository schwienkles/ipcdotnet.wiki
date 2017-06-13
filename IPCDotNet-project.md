# The project 
The project consists of multiple classes which are used for the inter proces communication.
the IPCPacket class contains all underlaying types of the IPC packet (including IPCHeader and IPCVariable)

## The IPCEndpoint
The IPCEndpoint is an abstract form of an IPCEndpoint which could be an UDP or TCP version. those versions are children of the IPCEndpoint.

## The IPCPacket
The IPCPacket contains a header and a content field. both are send to the endpoint of course. The header contains a set of variables, any variable name is usable by the user except for variables prefixed with two underscores '__'.