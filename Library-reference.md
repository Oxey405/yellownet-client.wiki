# YELLOWNET Library reference
Last updated : 2024/03/08

## About this library
This document contains the list of methods and properties available in the `yellownet` namespace.
All methods can be accessed by using `yellownet.<methodOrProperty>`

## Types
To avoid repeats in this document, types refer to specific tables organization that act as an instance of a class.
### `Packet`
- `ID` (int16) : The request ID which increments by 1 for each request to a service. It resets per session.
- `TYPE` (string) : The request type. Either `GTW`, `REQ`, `ASW`, `MSG` or `SYS`.
- `RESOURCE` (128 char string) : The resource concerned by the packet. It can be thought of as the last part of a URL but doesn't not have to follow the URL format.
- `BODY` (string) : The content of the request or the response. It needs to always contain at least one byte.
### `Method`
Either `SYS`, `GTW`, 'REQ', 'ASW', 'MSG'

## Callbacks
The list of callbacks that can be set on the YELLOWNET instance
### `.onPacketRecieved`
`.onPacketRecieved: function(packet: Packet)`
Override the `onPacketRecieved` callback that is executed when yellownet receives a packet. A function recieves as an argument `packet` that contains Packet table.

### `.onConnected`
`.onConnected: function()`
Overrides the `onConnected` callback that is executed when yellownet gets confirmation that the server<->client connection is established.

## Properties
List of properties in the `yellownet` object

### `.gateway`
`.gateway: boolean` Whether the connection to the gateway is established

### `.server`
`.server: boolean` Whether the connection to the server is established

### `.onGoingRequests` (internal)
`.onGoingRequests: Array<function(packet: Packet)>` contains the table of callbacks in a list where the index/key is the ID of the request.
*Note* : You shouldn't really access this as it is supposed to be an internal property.

### `.lastPacket`
`.lastPacket: Packet` contains the last packet received

### `.ID`
`.ID: number` Keeps track of the number of packets received and sent to know what ID should be the next packet.

## Methods

### `.decodePacket` (internal)
`.decodePacket(rawPacketString: string): Packet | null` parses a raw string into a packet or into null if the string is an invalid packet.

### `.handlePacket` (internal)
`.handlePacket(rawPacketString: string)` handles a raw string that is potentially a packet.

### `.sendPacket`
`.sendPacket(method: Method, resource: string, body: string)` sends the packet through Serial.

### `.sendRequest`
`.sendRequest(resource: string, body: string, callback: function(packet: Packet))` sends a `REQ` request packet and will call the callback with the `ASW` packet as the argument when the answer packet is sent by the server.