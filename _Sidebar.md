# Navigation
Quick Navigation for the RPG_Server navigation


## BitConverter
<details>
<summary>Child Objects!</summary>

>* [GetBytes](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#GetBytes) (boolean `x`) : byte[]
>* [GetBytes](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#GetBytes_0) (char `c`) : byte[]
>* [GetBytes](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#GetBytes_1) (double `x`) : byte[]
>* [GetBytes](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#GetBytes_2) (short `x`) : byte[]
>* [GetBytes](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#GetBytes_3) (int `x`) : byte[]
>* [GetBytes](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#GetBytes_4) (long `x`) : byte[]
>* [GetBytes](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#GetBytes_5) (float `x`) : byte[]
>* [GetBytes](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#GetBytes_6) (String `x`) : byte[]
>* [doubleToInt64Bits](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#doubleToInt64Bits) (double `x`) : long
>* [int64BitsToDouble](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#int64BitsToDouble) (long `x`) : double
>* [toBoolean](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#toBoolean) (byte[] `bytes`, int `index`) : boolean
>* [toChar](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#toChar) (byte[] `bytes`, int `index`) : char
>* [toDouble](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#toDouble) (byte[] `bytes`, int `index`) : double
>* [toInt16](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#toInt16) (byte[] `bytes`, int `index`) : short
>* [toInt32](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#toInt32) (byte[] `bytes`, int `index`) : int
>* [toInt64](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#toInt64) (byte[] `bytes`, int `index`) : long
>* [toSingle](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#toSingle) (byte[] `bytes`, int `index`) : float
>* [toString](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#toString_0) (byte[] `bytes`) : String
>* [toByteArray](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#toByteArray) (byte[] `bytes`) : Byte[]
>* [tobyteArray](https://github.com/JRG-Informatik/RPG_Server/wiki/BitConverter#tobyteArray) (Byte[] `Bytes`) : byte[]

</details>

---

## Client
<details>
<summary>Child Objects!</summary>

>* [new_Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#new_Client) (int `_id`, [Server](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#Server) `_server`) : constructor
>* [BroadcastTCPData](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#BroadcastTCPData) ([Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`) : void
>* [ID](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#ID) : int
>* [server](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#server) : [Server](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#Server)
>* [tcp](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#tcp) : [TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#TCPClient)

</details>

---

## Packet
<details>
<summary>Child Objects!</summary>

>* [ReadByte](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#ReadByte) () : byte
>* [ReadBytes](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#ReadBytes) (int `_length`) : byte[]
>* [ReadShort](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#ReadShort) () : short
>* [ReadInt](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#ReadInt) () : int
>* [ReadLong](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#ReadLong) () : long
>* [ReadFloat](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#ReadFloat) () : float
>* [ReadBoolean](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#ReadBoolean) () : boolean
>* [ReadString](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#ReadString) () : String
>* [toString](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#toString_0) () : String
>* [bytesToHex](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#bytesToHex) (byte[] `bytes`) : String
>* [close](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#close) () : void
>* [Length](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Length) () : return
>* [buffer](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#buffer) : List<Byte>
>* [readPos](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#readPos) : int
>* [disposed](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#disposed) : boolean

</details>

---

## Server
<details>
<summary>Child Objects!</summary>

>* [setServerEventCallback](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#setServerEventCallback) ([ServerEventCallback](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#ServerEventCallback) `_serverEventCallback`) : void
>* [getServerEventCallback](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#getServerEventCallback) () : [ServerEventCallback](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#ServerEventCallback)
>* [getPacketHandler](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#getPacketHandler) (int `id`) : [PacketHandler](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#PacketHandler)
>* [addPacketHandler](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#addPacketHandler) (int `id`, [PacketHandler](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#PacketHandler) `packetHandler`) : void
>* [addPacketHandlers](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#addPacketHandlers) (Map<Integer,  [PacketHandler](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#PacketHandler)> `_packetHandlers`) : void
>* [removePacketHandler](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#removePacketHandler) (int `id`) : void
>* [new_Server](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#new_Server) () : constructor
>* [Listen](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#Listen) (int `port`) : void
>* [Listen](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#Listen_0) (String `serverIp`, int `port`) : void
>* [TCPListen](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#TCPListen) () : void
>* [SendTCPData](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#SendTCPData) (int `_toClient`, [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`) : void
>* [SendTCPDataToAll](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#SendTCPDataToAll) ([Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`) : void
>* [SendTCPDataToAll](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#SendTCPDataToAll_0) (int `_exceptClient`, [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`) : void
>* [ExecuteOnMainThread](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#ExecuteOnMainThread) (Runnable `runnable`) : void
>* [ServerEventCallback](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#ServerEventCallback) : interface
>>* [OnClientConnection](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#OnClientConnection) ([Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `client`) : void
>>* [OnClientConnectionAuthenticated](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#OnClientConnectionAuthenticated) ([Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `client`) : void
>>* [OnClientDisconnect](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#OnClientDisconnect) ([Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `client`) : void
>>* [OnClientTCPDisconnect](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#OnClientTCPDisconnect) ([TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#TCPClient) `tcpClient`) : void
>>* [OnReceiveTCPPacket](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#OnReceiveTCPPacket) ([TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#TCPClient) `tcpClient`, [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `packet`) : void
>>* [OnDispatchTCPPacket](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#OnDispatchTCPPacket) ([TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#TCPClient) `tcpClient`, [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `packet`) : void
>* [PacketHandler](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#PacketHandler) : interface
>>* [callback](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#callback) (int `_fromClient`, [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`) : void
>* [server](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#server) : ServerSocket
>* [listen](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#listen) : boolean
>* [serverEventCallback](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#serverEventCallback) : [ServerEventCallback](https://github.com/JRG-Informatik/RPG_Server/wiki/Server#ServerEventCallback)

</details>

---

## TCPClient
<details>
<summary>Child Objects!</summary>

>* [new_TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#new_TCPClient) (int `_id`, [Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `_client`) : constructor
>* [Connect](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#Connect) (Socket `_socket`) : void
>* [ReadData](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#ReadData) () : void
>* [HandleData](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#HandleData) (byte[] `_data`) : boolean
>* [SendData](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#SendData) ([Packet](#Packet) `_packet`) : void
>* [Disconnect](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#Disconnect) () : void
>* [client](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#client) : [Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client)
>* [ID](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#ID) : int
>* [socket](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#socket) : Socket
>* [receivedData](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#receivedData) : [Packet](#Packet)
>* [stream](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#stream) : InputStream
>* [connected](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#connected) : boolean
>* [receiveBufferSize](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#receiveBufferSize) : int

</details>

---

## ThreadManager
<details>
<summary>Child Objects!</summary>

>* [ExecuteOnMainThread](https://github.com/JRG-Informatik/RPG_Server/wiki/ThreadManager#ExecuteOnMainThread) (Runnable `runnable`) : void
>* [UpdateMain](https://github.com/JRG-Informatik/RPG_Server/wiki/ThreadManager#UpdateMain) () : void

</details>

---
