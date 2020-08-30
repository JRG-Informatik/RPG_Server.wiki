# Navigation
Quick Navigation for the RPG_Server navigation


## BitConverter
<details>
<summary>Child Objects!</summary>

>* [GetBytes](#GetBytes) (boolean `x`) : byte[]
>* [GetBytes](#GetBytes_0) (char `c`) : byte[]
>* [GetBytes](#GetBytes_1) (double `x`) : byte[]
>* [GetBytes](#GetBytes_2) (short `x`) : byte[]
>* [GetBytes](#GetBytes_3) (int `x`) : byte[]
>* [GetBytes](#GetBytes_4) (long `x`) : byte[]
>* [GetBytes](#GetBytes_5) (float `x`) : byte[]
>* [GetBytes](#GetBytes_6) (String `x`) : byte[]
>* [doubleToInt64Bits](#doubleToInt64Bits) (double `x`) : long
>* [int64BitsToDouble](#int64BitsToDouble) (long `x`) : double
>* [toBoolean](#toBoolean) (byte[] `bytes`, int `index`) : boolean
>* [toChar](#toChar) (byte[] `bytes`, int `index`) : char
>* [toDouble](#toDouble) (byte[] `bytes`, int `index`) : double
>* [toInt16](#toInt16) (byte[] `bytes`, int `index`) : short
>* [toInt32](#toInt32) (byte[] `bytes`, int `index`) : int
>* [toInt64](#toInt64) (byte[] `bytes`, int `index`) : long
>* [toSingle](#toSingle) (byte[] `bytes`, int `index`) : float
>* [toString](#toString_0) (byte[] `bytes`) : String
>* [toByteArray](#toByteArray) (byte[] `bytes`) : Byte[]
>* [tobyteArray](#tobyteArray) (Byte[] `Bytes`) : byte[]

</details>

---

## Client
<details>
<summary>Child Objects!</summary>

>* [new_Client](#new_Client) (int `_id`, [Server](#Server) `_server`) : constructor
>* [BroadcastTCPData](#BroadcastTCPData) ([Packet](#Packet) `_packet`) : void
>* [ID](#ID) : int
>* [server](#server) : [Server](#Server)
>* [tcp](#tcp) : [TCPClient](#TCPClient)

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

</details>

---

## ThreadManager
<details>
<summary>Child Objects!</summary>

>* [ExecuteOnMainThread](#ExecuteOnMainThread) (Runnable `runnable`) : void
>* [UpdateMain](#UpdateMain) () : void

</details>

---
