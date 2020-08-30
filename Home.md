# RPG_Server
Documentation


## [BitConverter](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter)

## Client
<details>
<summary>Child Objects!</summary>

>* [new_Client](#new_Client) (int `_id`, [Server](#Server) `_server`) : constructor
>* [BroadcastTCPData](#BroadcastTCPData) ([Packet](#Packet) `_packet`) : void
>* [ID](#ID) : int
>* [server](#server) : [Server](#Server)
>* [tcp](#tcp) : [TCPClient](#TCPClient)



>### new_Client
>
>Type | Identifier | Parameter
>--- | --- | ---
>constructor | public | int `_id`
>&nbsp; | &nbsp; | [Server](#Server) `_server`
>
>
>
>    
>### BroadcastTCPData
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | [Packet](#Packet) `_packet`
>
>
>
>    
>### ID
>
>Type | Identifier 
>--- | --- 
>int | public
>
>
>
>    
>### server
>
>Type | Identifier 
>--- | --- 
>[Server](#Server) | public
>
>
>
>    
>### tcp
>
>Type | Identifier 
>--- | --- 
>[TCPClient](#TCPClient) | public
>
>
>
>    
</details>

---

## Packet
<details>
<summary>Child Objects!</summary>

>* [ReadByte](#ReadByte) () : byte
>* [ReadBytes](#ReadBytes) (int `_length`) : byte[]
>* [ReadShort](#ReadShort) () : short
>* [ReadInt](#ReadInt) () : int
>* [ReadLong](#ReadLong) () : long
>* [ReadFloat](#ReadFloat) () : float
>* [ReadBoolean](#ReadBoolean) () : boolean
>* [ReadString](#ReadString) () : String
>* [toString](#toString_0) () : String
>* [bytesToHex](#bytesToHex) (byte[] `bytes`) : String
>* [close](#close) () : void
>* [Length](#Length) () : return
>* [buffer](#buffer) : List<Byte>
>* [readPos](#readPos) : int
>* [disposed](#disposed) : boolean



>### ReadByte
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte | public | &nbsp;
>
>
>
>    
>### ReadBytes
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | public | int `_length`
>
>
>
>    
>### ReadShort
>
>Type | Identifier | Parameter
>--- | --- | ---
>short | public | &nbsp;
>
>
>
>    
>### ReadInt
>
>Type | Identifier | Parameter
>--- | --- | ---
>int | public | &nbsp;
>
>
>
>    
>### ReadLong
>
>Type | Identifier | Parameter
>--- | --- | ---
>long | public | &nbsp;
>
>
>
>    
>### ReadFloat
>
>Type | Identifier | Parameter
>--- | --- | ---
>float | public | &nbsp;
>
>
>
>    
>### ReadBoolean
>
>Type | Identifier | Parameter
>--- | --- | ---
>boolean | public | &nbsp;
>
>
>
>    
>### ReadString
>
>Type | Identifier | Parameter
>--- | --- | ---
>String | public | &nbsp;
>
>
>
>    
>### <a name="toString_0"></a>toString
>
>Type | Identifier | Parameter
>--- | --- | ---
>String | public | &nbsp;
>
>
>
>    
>### bytesToHex
>
>Type | Identifier | Parameter
>--- | --- | ---
>String | static | byte[] `bytes`
>
>
>
>    
>### close
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | &nbsp;
>
>
>
>    
>### Length
>
>Type | Identifier | Parameter
>--- | --- | ---
>return | &nbsp; | &nbsp;
>
>
>
>    
>### buffer
>
>Type | Identifier 
>--- | --- 
>List<Byte> | private
>
>
>
>    
>### readPos
>
>Type | Identifier 
>--- | --- 
>int | private
>
>
>
>    
>### disposed
>
>Type | Identifier 
>--- | --- 
>boolean | private
>
>
>
>    
</details>

---

## Server
<details>
<summary>Child Objects!</summary>

>* [setServerEventCallback](#setServerEventCallback) ([ServerEventCallback](#ServerEventCallback) `_serverEventCallback`) : void
>* [getServerEventCallback](#getServerEventCallback) () : [ServerEventCallback](#ServerEventCallback)
>* [getPacketHandler](#getPacketHandler) (int `id`) : [PacketHandler](#PacketHandler)
>* [addPacketHandler](#addPacketHandler) (int `id`, [PacketHandler](#PacketHandler) `packetHandler`) : void
>* [addPacketHandlers](#addPacketHandlers) (Map<Integer,  PacketHandler> `_packetHandlers`) : void
>* [removePacketHandler](#removePacketHandler) (int `id`) : void
>* [new_Server](#new_Server) () : constructor
>* [Listen](#Listen) (int `port`) : void
>* [Listen](#Listen_0) (String `serverIp`, int `port`) : void
>* [TCPListen](#TCPListen) () : void
>* [SendTCPData](#SendTCPData) (int `_toClient`, [Packet](#Packet) `_packet`) : void
>* [SendTCPDataToAll](#SendTCPDataToAll) ([Packet](#Packet) `_packet`) : void
>* [SendTCPDataToAll](#SendTCPDataToAll_0) (int `_exceptClient`, [Packet](#Packet) `_packet`) : void
>* [ExecuteOnMainThread](#ExecuteOnMainThread) (Runnable `runnable`) : void
>* [ServerEventCallback](#ServerEventCallback) : interface
>>* [OnClientConnection](#OnClientConnection) ([Client](#Client) `client`) : void
>>* [OnClientConnectionAuthenticated](#OnClientConnectionAuthenticated) ([Client](#Client) `client`) : void
>>* [OnClientDisconnect](#OnClientDisconnect) ([Client](#Client) `client`) : void
>>* [OnClientTCPDisconnect](#OnClientTCPDisconnect) ([TCPClient](#TCPClient) `tcpClient`) : void
>>* [OnReceiveTCPPacket](#OnReceiveTCPPacket) ([TCPClient](#TCPClient) `tcpClient`, [Packet](#Packet) `packet`) : void
>>* [OnDispatchTCPPacket](#OnDispatchTCPPacket) ([TCPClient](#TCPClient) `tcpClient`, [Packet](#Packet) `packet`) : void
>* [PacketHandler](#PacketHandler) : interface
>>* [callback](#callback) (int `_fromClient`, [Packet](#Packet) `_packet`) : void
>* [server](#server) : ServerSocket
>* [listen](#listen) : boolean
>* [serverEventCallback](#serverEventCallback) : [ServerEventCallback](#ServerEventCallback)



>### setServerEventCallback
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | [ServerEventCallback](#ServerEventCallback) `_serverEventCallback`
>
>
>
>    
>### getServerEventCallback
>
>Type | Identifier | Parameter
>--- | --- | ---
>[ServerEventCallback](#ServerEventCallback) | public | &nbsp;
>
>
>
>    
>### getPacketHandler
>
>Type | Identifier | Parameter
>--- | --- | ---
>[PacketHandler](#PacketHandler) | public | int `id`
>
>
>
>    
>### addPacketHandler
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | int `id`
>&nbsp; | &nbsp; | [PacketHandler](#PacketHandler) `packetHandler`
>
>
>
>    
>### addPacketHandlers
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | Map<Integer,  PacketHandler> `_packetHandlers`
>
>
>
>    
>### removePacketHandler
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | int `id`
>
>
>
>    
>### new_Server
>
>Type | Identifier | Parameter
>--- | --- | ---
>constructor | public | &nbsp;
>
>
>
>    
>### Listen
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | int `port`
>
>
>
>    
>### <a name="Listen_0"></a>Listen
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | String `serverIp`
>&nbsp; | &nbsp; | int `port`
>
>
>
>    
>### TCPListen
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | private | &nbsp;
>
>
>
>    
>### SendTCPData
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | int `_toClient`
>&nbsp; | &nbsp; | [Packet](#Packet) `_packet`
>
>
>
>    
>### SendTCPDataToAll
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | [Packet](#Packet) `_packet`
>
>
>
>    
>### <a name="SendTCPDataToAll_0"></a>SendTCPDataToAll
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | int `_exceptClient`
>&nbsp; | &nbsp; | [Packet](#Packet) `_packet`
>
>
>
>    
>### ExecuteOnMainThread
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | Runnable `runnable`
>
>
>
>    
>### ServerEventCallback
>
>Type | Identifier 
>--- | --- 
>interface | public
>&nbsp; | static
>
>
>
><details>
><summary>Child Objects!</summary>
>
>
>>### OnClientConnection
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [Client](#Client) `client`
>>
>>
>>
>>    
>>### OnClientConnectionAuthenticated
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [Client](#Client) `client`
>>
>>
>>
>>    
>>### OnClientDisconnect
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [Client](#Client) `client`
>>
>>
>>
>>    
>>### OnClientTCPDisconnect
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [TCPClient](#TCPClient) `tcpClient`
>>
>>
>>
>>    
>>### OnReceiveTCPPacket
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [TCPClient](#TCPClient) `tcpClient`
>>&nbsp; | &nbsp; | [Packet](#Packet) `packet`
>>
>>
>>
>>    
>>### OnDispatchTCPPacket
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [TCPClient](#TCPClient) `tcpClient`
>>&nbsp; | &nbsp; | [Packet](#Packet) `packet`
>>
>>
>>
>>    
>
>---
></details>
>
>    
>### PacketHandler
>
>Type | Identifier 
>--- | --- 
>interface | public
>&nbsp; | static
>
>
>
><details>
><summary>Child Objects!</summary>
>
>
>>### callback
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | int `_fromClient`
>>&nbsp; | &nbsp; | [Packet](#Packet) `_packet`
>>
>>
>>
>>    
>
>---
></details>
>
>    
>### server
>
>Type | Identifier 
>--- | --- 
>ServerSocket | private
>
>
>
>    
>### listen
>
>Type | Identifier 
>--- | --- 
>boolean | private
>
>
>
>    
>### serverEventCallback
>
>Type | Identifier 
>--- | --- 
>[ServerEventCallback](#ServerEventCallback) | private
>
>
>
>    
</details>

---

## TCPClient
<details>
<summary>Child Objects!</summary>

>* [new_TCPClient](#new_TCPClient) (int `_id`, [Client](#Client) `_client`) : constructor
>* [Connect](#Connect) (Socket `_socket`) : void
>* [ReadData](#ReadData) () : void
>* [HandleData](#HandleData) (byte[] `_data`) : boolean
>* [SendData](#SendData) ([Packet](#Packet) `_packet`) : void
>* [Disconnect](#Disconnect) () : void
>* [client](#client) : [Client](#Client)
>* [ID](#ID) : int
>* [socket](#socket) : Socket
>* [receivedData](#receivedData) : [Packet](#Packet)
>* [stream](#stream) : InputStream
>* [connected](#connected) : boolean
>* [receiveBufferSize](#receiveBufferSize) : int



>### new_TCPClient
>
>Type | Identifier | Parameter
>--- | --- | ---
>constructor | public | int `_id`
>&nbsp; | &nbsp; | [Client](#Client) `_client`
>
>
>
>    
>### Connect
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | Socket `_socket`
>
>
>
>    
>### ReadData
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | &nbsp;
>
>
>
>    
>### HandleData
>
>Type | Identifier | Parameter
>--- | --- | ---
>boolean | private | byte[] `_data`
>
>
>
>    
>### SendData
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | [Packet](#Packet) `_packet`
>
>
>
>    
>### Disconnect
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | &nbsp;
>
>
>
>    
>### client
>
>Type | Identifier 
>--- | --- 
>[Client](#Client) | public
>
>
>
>    
>### ID
>
>Type | Identifier 
>--- | --- 
>int | private
>
>
>
>    
>### socket
>
>Type | Identifier 
>--- | --- 
>Socket | private
>
>
>
>    
>### receivedData
>
>Type | Identifier 
>--- | --- 
>[Packet](#Packet) | private
>
>
>
>    
>### stream
>
>Type | Identifier 
>--- | --- 
>InputStream | private
>
>
>
>    
>### connected
>
>Type | Identifier 
>--- | --- 
>boolean | private
>
>
>
>    
>### receiveBufferSize
>
>Type | Identifier 
>--- | --- 
>int | public
>
>
>
>    
</details>

---

## ThreadManager
<details>
<summary>Child Objects!</summary>

>* [ExecuteOnMainThread](#ExecuteOnMainThread) (Runnable `runnable`) : void
>* [UpdateMain](#UpdateMain) () : void



>### ExecuteOnMainThread
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | Runnable `runnable`
>
>
>
>    
>### UpdateMain
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | &nbsp;
>
>
>
>    
</details>

---
