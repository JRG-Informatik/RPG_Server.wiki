
# RPG_Server Docs

***

## Server
<details>
<summary>Click to see details!</summary>

* [new Server](#new-server) ( ) : constructor
* [setServerEventCallback](#setServerEventCallback) ([ServerEventCallback](#ServerEventCallback) `_serverEventCallback`) : void
* [getServerEventCallback](#getServerEventCallback) ( ) : ServerEventCallback
* [getPacketHandler](#getPacketHandler) (int `id`, [PacketHandler](#PacketHandler) `_packetHandler`) : PacketHandler
* [addPacketHandler](#addPacketHandler) (int `id`, [PacketHandler](#PacketHandler) `_packetHandler`) : void
* [addPacketHandlers](#addPacketHandlers) (Map<Integer, [`PacketHandler`](###PacketHandler)> `_packetHandlers`) : void
* [removePacketHandler](#removePacketHandler) (int `_id`) : void
* [Listen](#Listen) (String `serverIp`, int `port`) : void
* [SendTCPData](#SendTCPData) (int `_toClient`, [Packet](#Packet) `_packet`) : void
* [SendTCPDataToAll](#SendTCPDataToAll) (int `_exceptClient`, [Packet](#Packet) `_packet`) : void
* [ExecuteOnMainThread](#ExecuteOnMainThread) (Runnable `runnable`) : void
### new Server
Type | Parameter
--- | ---
constructor | 

Creates a new [`Server`](#Server) Object
### setServerEventCallback
Type | Parameter
--- | ---
void | [ServerEventCallback](#ServerEventCallback) _serverEventCallback 


Sets the [`ServerEventCallback`](#ServerEventCallback) object of the [`Server`](#Server) object
### getServerEventCallback
Type | Parameter
--- | ---
ServerEventCallback | 

Returns the [`ServerEventCallback`](#ServerEventCallback) object of the [`Server`](#Server) object
### getPacketHandler
Type | Parameter
--- | ---
PacketHandler | int id 
 &nbsp; | [PacketHandler](#PacketHandler) _packetHandler 


Returns the [`PacketHandler`](#PacketHandler) object of the [`Server`](#Server) object
### addPacketHandler
Type | Parameter
--- | ---
void | int id 
 &nbsp; | [PacketHandler](#PacketHandler) _packetHandler 


Adds a [`PacketHandler`](#PacketHandler) object to the [`PacketHandler`](#PacketHandler) List of the [`Server`](#Server) object
### addPacketHandlers
Type | Parameter
--- | ---
void | Map<Integer, [`PacketHandler`](###PacketHandler)> _packetHandlers 


Adds a Collection of [`PacketHandler`](#PacketHandler) objects to the [`PacketHandler`](#PacketHandler) List of the [`Server`](#Server) object
### removePacketHandler
Type | Parameter
--- | ---
void | int _id 


Removes the [`PacketHandler`](#PacketHandler) with the given `_id` from the [`PacketHandler`](#PacketHandler) List of the [`Server`](#Server) object
### Listen
Type | Parameter
--- | ---
void | String serverIp 
 &nbsp; | int port 


Tries ro listen on `serverIp` with the given `port`.
Throws Exception if connection failes
### SendTCPData
Type | Parameter
--- | ---
void | int _toClient 
 &nbsp; | [Packet](#Packet) _packet 


sends the [`Packet`](#Packet) to the specified Client
### SendTCPDataToAll
Type | Parameter
--- | ---
void | int _exceptClient 
 &nbsp; | [Packet](#Packet) _packet 


sends the [`Packet`](#Packet) to all except the specified Client
### ExecuteOnMainThread
Type | Parameter
--- | ---
void | Runnable runnable 


Executes the given `Runnable`on the main thread of the [`Server`](#Server) object
</details>

## ServerEventCallback
<details>
<summary>Click to see details!</summary>

</details>

## PacketHandler
<details>
<summary>Click to see details!</summary>

</details>

## Packet
<details>
<summary>Click to see details!</summary>

</details>

## TCPClient
<details>
<summary>Click to see details!</summary>

</details>

## Client
<details>
<summary>Click to see details!</summary>

</details>

