# The project 
The project consists of multiple classes which are used for the inter proces communication.
the IPCPacket class contains all underlaying types of the IPC packet (including IPCHeader and IPCVariable)

## The IPCEndpoint
The IPCEndpoint is an abstract form of an IPCEndpoint which could be an UDP or TCP version. those versions are children of the IPCEndpoint.

## The IPCPacket
The IPCPacket contains a header and a content field. both are send to the endpoint of course. The header contains a set of variables, any variable name is usable by the user except for variables prefixed with two underscores '__'.

## The IPCHeader
no content yet

## The IPCVariable
The IPCVariables are put in the IPCHeader and contain a Key and a Value. when send over the net, a few ascii characters are used for splitting the variable names. these characters are forbidden for use in the key/value:
-SOH (Start of heading) equals 0x01
-STX (Start of text) equals 0x02
-ETX (End of text) equals 0x03
-EOT (End of transmission) equals 0x04
-ENQ (Enquiry) equals 0x05

The packet normally looks something like this

[SOH][STX]keycontent[ENQ]valuecontent[ETX][STX]key2content[ENQ]value2content[ETX][EOT]CONTENTCONTENTCONTENT

*text enclosed in [] brackets are 1 byte total, for instance [SOH] equals to x01 in a real world scenario, these characters are non printable.