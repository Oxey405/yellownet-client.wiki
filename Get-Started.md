# Getting Started
## Prerequisites
To use the client library, you just need a few things
- Basic Playdate Lua programming knowledge & experience
- A **PHYSICAL DEVICE**
- Some basic networking comprehension
- A YELLOWNET server (see [the YELLOWNET server library repository](https://github.com/Oxey405/yellownet-server))
- A local YELLOWNET gateway (see [the YELLOWNET gateway repository](https://github.com/Oxey405/yellownet-gateway))
## Starting to program
First download the `yellownet.lua` file inside the source folder of this repository.
Put this file in your source folder of your Lua project...

In your `main.lua` file, import the library using `import "path_to_yellownet.lua"`

## A few things to know
- You need to have your Playdate connected to your computer
- Your computer needs to have a recent browser with WebSerial
- You need to have the local YELLOWNET gateway (which means you have to **READ THE GATEWAY MANUAL**)

## Take inspiration from the example `main.lua`
The example provided is full of ideas. So take a look and try and understand what each line does.
The library is designed like how a Javascript developer would expect. So it uses event-based callbacks contained in variables.

## Packet structure (extract from the specs)
#### 3.2.1 Anatomy of a packet
All YELLOWNET packets are **ASCII encoded** and follow a precise pattern :
```
<ID>.<TYPE>;<RESOURCE>|<BODY>
```
- `ID` (int16) : The request ID which increments by 1 for each request to a service. It resets per session.
- `TYPE` (string) : The request type. Either `GTW`, `REQ`, `ASW`, `MSG` or `SYS`.
- `RESOURCE` (128 char string) : The resource concerned by the packet. It can be thought of as the last part of a URL but doesn't not have to follow the URL format.
- `BODY` (string) : The content of the request or the response. It needs to always contain at least one byte.



## Understanding `REQ` & `ASW` packets
`REQ` packets are sent by the client to request something to the server on a specific `resource` (think of it as the URL of what you are requesting).
The `body` can be used to provide additional data. **THE BODY MUST ALWAYS CONTAIN AT LEAST ONE BYTE OF DATA !**

Those `REQ` packets prompt the server to send a `ASW` packet with the same `ID` and the same `resource`.
To make a request, use the following method (extract from the client library code) : 
```lua
---Sends a request
---@param resource string
---@param body string
---@param callback fun(packet: Packet)
function yellownet.sendRequest(resource, body, callback)
    yellownet.ID = yellownet.ID + 1
    print(yellownet.ID .. "." .. "REQ" .. ";" .. resource .. "|" .. body)
    print(yellownet.ID)
    yellownet.onGoingRequests[yellownet.ID .. ""] = callback;
end
```
We can see the `sendPacket` method takes in 3 arguments : the `resource`, the `body` and the `callback` which is **a function that takes a packet as an argument**

The client library will call the callback defined when you used the `yellownet.sendPacket` method.
You can of course use that as a small HTTP-like request system.

## `MSG` packets (are coming soon)
Stay on stand-by!
