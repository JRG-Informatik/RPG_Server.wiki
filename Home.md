# RPG_Server Docs

***

## Server
* [new Server()](###Server) : constructor
* [setServerEventCallback](###setServerEventCallback) ([ServerEventCallback](##ServerEventCallback) `_serverEventCallback`) : void
* [getServerEventCallback](###getServerEventCallback) ( ) : [`ServerEventCallback`](##ServerEventCallback)
* getPacketHandler (int `_id`) : [PacketHandler](##PacketHandler)
* addPacketHandler (int id, [PacketHandler](##PacketHandler) `_packetHandler`) : void
* addPacketHandlers (Map<Integer, [PacketHandler](##PacketHandler)> `_packetHandlers`) : void
* removePacketHandler (int _id) : void

### new Server()
Type |  Parameter
--- | ---
constructor | 

Creates a new Server Object

### setServerEventCallback([ServerEventCallback](##ServerEventCallback) _serverEventCallback)
Type | Parameter
--- |  ---
void | [ServerEventCallback](##ServerEventCallback) _serverEventCallback

Sets the given [`ServerEventCallback`](##ServerEventCallback)

### getServerEventCallback()
Type | Parameter
--- |  ---
[`ServerEventCallback`](##ServerEventCallback) |

Returns the [`ServerEventCallback`](##ServerEventCallback) object of the [`Server`](##Server) object
## PacketHandler
## ServerEventCallback
