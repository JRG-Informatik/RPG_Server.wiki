## TCPClient

>* [new_TCPClient](#new_TCPClient) (int `_id`, [Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `_client`) : constructor
>* [Connect](#Connect) (Socket `_socket`) : void
>* [ReadData](#ReadData) () : void
>* [HandleData](#HandleData) (byte[] `_data`) : boolean
>* [SendData](#SendData) ([Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`) : void
>* [Disconnect](#Disconnect) () : void
>* [client](#client) : [Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client)
>* [ID](#ID) : int
>* [socket](#socket) : Socket
>* [receivedData](#receivedData) : [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet)
>* [stream](#stream) : InputStream
>* [connected](#connected) : boolean
>* [receiveBufferSize](#receiveBufferSize) : int



>### new_TCPClient
>
>Type | Identifier | Parameter
>--- | --- | ---
>constructor | public | int `_id`
>&nbsp; | &nbsp; | [Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) `_client`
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
>void | public | [Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) `_packet`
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
>[Client](https://github.com/JRG-Informatik/RPG_Server/wiki/Client#Client) | public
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
>[Packet](https://github.com/JRG-Informatik/RPG_Server/wiki/Packet#Packet) | private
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