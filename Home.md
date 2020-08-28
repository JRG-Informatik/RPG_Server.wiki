
  # RPG_Server Docs

  ***

  ## BitConverter
<details>
<summary>Click to see details!</summary>

* [toDouble](#toDouble) (byte[] `bytes`, int `index`) : double
### toDouble
  Type | Parameter
  --- | ---
  double | byte[] bytes 
 &nbsp; | int index 


  
  </details>

## Client
<details>
<summary>Click to see details!</summary>

* [Client](#Client) (int `_id`, [Server](#Server) `_server`) : 
* [BroadcastTCPData](#BroadcastTCPData) ([Packet](#Packet) `_packet`) : void
### Client
  Type | Parameter
  --- | ---
   | int _id 
 &nbsp; | [Server](#Server) _server 


  
  ### BroadcastTCPData
  Type | Parameter
  --- | ---
  void | [Packet](#Packet) _packet 


  
  </details>

## Packet
<details>
<summary>Click to see details!</summary>

* [ReadByte](#ReadByte) ( ) : byte
* [ReadShort](#ReadShort) ( ) : short
* [ReadInt](#ReadInt) ( ) : int
* [ReadLong](#ReadLong) ( ) : long
* [ReadFloat](#ReadFloat) ( ) : float
* [ReadBoolean](#ReadBoolean) ( ) : boolean
* [ReadString](#ReadString) ( ) : String
* [toString](#toString) ( ) : String
### ReadByte
  Type | Parameter
  --- | ---
  byte | 

  
  ### ReadShort
  Type | Parameter
  --- | ---
  short | 

  
  ### ReadInt
  Type | Parameter
  --- | ---
  int | 

  
  ### ReadLong
  Type | Parameter
  --- | ---
  long | 

  
  ### ReadFloat
  Type | Parameter
  --- | ---
  float | 

  
  ### ReadBoolean
  Type | Parameter
  --- | ---
  boolean | 

  
  ### ReadString
  Type | Parameter
  --- | ---
  String | 

  
  ### toString
  Type | Parameter
  --- | ---
  String | 

  
  </details>

## Server
<details>
<summary>Click to see details!</summary>

* [setServerEventCallback](#setServerEventCallback) (ServerEventCallback `_serverEventCallback`) : void
* [getServerEventCallback](#getServerEventCallback) ( ) : ServerEventCallback
* [getPacketHandler](#getPacketHandler) (int `id`) : PacketHandler
* [addPacketHandler](#addPacketHandler) (int `id`, PacketHandler `packetHandler`) : void
* [addPacketHandlers](#addPacketHandlers) (Map<Integer, PacketHandler> `_packetHandlers`) : void
* [removePacketHandler](#removePacketHandler) (int `id`) : void
* [Server](#Server) ( ) : 
* [SendTCPData](#SendTCPData) (int `_toClient`, [Packet](#Packet) `_packet`) : void
* [SendTCPDataToAll](#SendTCPDataToAll) (int `_exceptClient`, [Packet](#Packet) `_packet`) : void
* [ExecuteOnMainThread](#ExecuteOnMainThread) (Runnable `runnable`) : void
### setServerEventCallback
  Type | Parameter
  --- | ---
  void | ServerEventCallback _serverEventCallback 


  
  ### getServerEventCallback
  Type | Parameter
  --- | ---
  ServerEventCallback | 

  
  ### getPacketHandler
  Type | Parameter
  --- | ---
  PacketHandler | int id 


  
  ### addPacketHandler
  Type | Parameter
  --- | ---
  void | int id 
 &nbsp; | PacketHandler packetHandler 


  
  ### addPacketHandlers
  Type | Parameter
  --- | ---
  void | Map<Integer, PacketHandler> _packetHandlers 


  
  ### removePacketHandler
  Type | Parameter
  --- | ---
  void | int id 


  
  ### Server
  Type | Parameter
  --- | ---
   | 

  
  ### SendTCPData
  Type | Parameter
  --- | ---
  void | int _toClient 
 &nbsp; | [Packet](#Packet) _packet 


  
  ### SendTCPDataToAll
  Type | Parameter
  --- | ---
  void | int _exceptClient 
 &nbsp; | [Packet](#Packet) _packet 


  
  ### ExecuteOnMainThread
  Type | Parameter
  --- | ---
  void | Runnable runnable 


  
  </details>

## TCPClient
<details>
<summary>Click to see details!</summary>

* [TCPClient](#TCPClient) (int `_id`, [Client](#Client) `_client`) : 
* [ReadData](#ReadData) ( ) : void
* [SendData](#SendData) ([Packet](#Packet) `_packet`) : void
* [Disconnect](#Disconnect) ( ) : void
### TCPClient
  Type | Parameter
  --- | ---
   | int _id 
 &nbsp; | [Client](#Client) _client 


  
  ### ReadData
  Type | Parameter
  --- | ---
  void | 

  
  ### SendData
  Type | Parameter
  --- | ---
  void | [Packet](#Packet) _packet 


  
  ### Disconnect
  Type | Parameter
  --- | ---
  void | 

  
  </details>

## ThreadManager
<details>
<summary>Click to see details!</summary>

* [ExecuteOnMainThread](#ExecuteOnMainThread) (Runnable `runnable`) : void
* [UpdateMain](#UpdateMain) ( ) : void
### ExecuteOnMainThread
  Type | Parameter
  --- | ---
  void | Runnable runnable 


  
  ### UpdateMain
  Type | Parameter
  --- | ---
  void | 

  
  </details>

