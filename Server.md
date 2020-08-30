## Server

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
>* [SendTCPData](#SendTCPData) (int `_toClient`, [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`) : void
>* [SendTCPDataToAll](#SendTCPDataToAll) ([Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`) : void
>* [SendTCPDataToAll](#SendTCPDataToAll_0) (int `_exceptClient`, [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`) : void
>* [ExecuteOnMainThread](#ExecuteOnMainThread) (Runnable `runnable`) : void
>* [ServerEventCallback](#ServerEventCallback) : interface
>>* [OnClientConnection](#OnClientConnection) ([Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `client`) : void
>>* [OnClientConnectionAuthenticated](#OnClientConnectionAuthenticated) ([Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `client`) : void
>>* [OnClientDisconnect](#OnClientDisconnect) ([Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `client`) : void
>>* [OnClientTCPDisconnect](#OnClientTCPDisconnect) ([TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#TCPClient) `tcpClient`) : void
>>* [OnReceiveTCPPacket](#OnReceiveTCPPacket) ([TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#TCPClient) `tcpClient`, [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `packet`) : void
>>* [OnDispatchTCPPacket](#OnDispatchTCPPacket) ([TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#TCPClient) `tcpClient`, [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `packet`) : void
>* [PacketHandler](#PacketHandler) : interface
>>* [callback](#callback) (int `_fromClient`, [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`) : void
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
>&nbsp; | &nbsp; | [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`
>
>
>
>    
>### SendTCPDataToAll
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`
>
>
>
>    
>### <a name="SendTCPDataToAll_0"></a>SendTCPDataToAll
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | int `_exceptClient`
>&nbsp; | &nbsp; | [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`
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
>
>>### OnClientConnection
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `client`
>>
>>
>>
>>    
>>### OnClientConnectionAuthenticated
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `client`
>>
>>
>>
>>    
>>### OnClientDisconnect
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `client`
>>
>>
>>
>>    
>>### OnClientTCPDisconnect
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#TCPClient) `tcpClient`
>>
>>
>>
>>    
>>### OnReceiveTCPPacket
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#TCPClient) `tcpClient`
>>&nbsp; | &nbsp; | [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `packet`
>>
>>
>>
>>    
>>### OnDispatchTCPPacket
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [TCPClient](https://github.com/JRG-Informatik/RPG_Server/wiki/TCPClient#TCPClient) `tcpClient`
>>&nbsp; | &nbsp; | [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `packet`
>>
>>
>>
>>    
>
>
>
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
>
>>### callback
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | int `_fromClient`
>>&nbsp; | &nbsp; | [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`
>>
>>
>>
>>    
>
>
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