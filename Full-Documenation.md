# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`namespace `[`SimpleWebSocketServerLibrary`](#namespace_simple_web_socket_server_library) | 

# namespace `SimpleWebSocketServerLibrary` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`SimpleWebSocketServerLibrary::SimpleWebSocketServer`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server) | Middleware class for interfacing with the [WebSocketHandler](#class_simple_web_socket_server_library_1_1_web_socket_handler) and [WebSocketHttpServer](#class_simple_web_socket_server_library_1_1_web_socket_http_server) class.
`class `[`SimpleWebSocketServerLibrary::SimpleWebSocketServerSettings`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings) | Provides settings and default values for the [SimpleWebSocketServer](#class_simple_web_socket_server_library_1_1_simple_web_socket_server) Class.
`class `[`SimpleWebSocketServerLibrary::WebSocketClientInfo`](#class_simple_web_socket_server_library_1_1_web_socket_client_info) | Provides information about a connected client.
`class `[`SimpleWebSocketServerLibrary::WebSocketEventArg`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg) | Contains information about a occured event.
`class `[`SimpleWebSocketServerLibrary::WebSocketHandler`](#class_simple_web_socket_server_library_1_1_web_socket_handler) | Class contains handler for handeling multiple websocket clients and hubs.
`class `[`SimpleWebSocketServerLibrary::WebSocketHttpServer`](#class_simple_web_socket_server_library_1_1_web_socket_http_server) | Runs the http server where a client needs to connect to.
`class `[`SimpleWebSocketServerLibrary::WebSocketMessageContainer`](#class_simple_web_socket_server_library_1_1_web_socket_message_container) | Contains information about a websocket client message.
`class `[`SimpleWebSocketServerLibrary::WebSocketServer`](#class_simple_web_socket_server_library_1_1_web_socket_server) | Runs the websocket server to communicate with a client.

# class `SimpleWebSocketServerLibrary::SimpleWebSocketServer` 

Middleware class for interfacing with the [WebSocketHandler](#class_simple_web_socket_server_library_1_1_web_socket_handler) and [WebSocketHttpServer](#class_simple_web_socket_server_library_1_1_web_socket_http_server) class.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`SimpleWebSocketServer`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1af3cde755fdb2781292c27174161508ed)`(`[`SimpleWebSocketServerSettings`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings)` settings)` | Constructor for setting up the Library.
`public inline  `[`SimpleWebSocketServer`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1adb600b8e26bb7a91c7e8a196de1c3c68)`()` | Overload constructor for setting up library with default values.
`public inline async Task `[`StartServerAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a14730d592f2fdd3278a8df1403ebd672)`()` | Starts running the server async.
`public inline void `[`StartServer`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1ad354c38a3f5583fe213ab913085c320a)`()` | Starts running the server async.
`public inline async Task< bool > `[`SendTextMessageAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1aefe75fd888dea52bd64108dd03abed61)`(string messageToSend,string clientId)` | Overload method for sending text messages to a specific client, using it's id, asynchronous.
`public inline bool `[`SendTextMessage`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a4ea5479402f769e2e73a8bcc06b654b1)`(string messageToSend,string clientId)` | Overload method for sending text messages to a specific client, using it's id, synchronous.
`public inline async Task< bool > `[`SendBinaryMessageAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a9d94bdf3e2964c65cafc62a80102a28c)`(byte [] messageToSend,string clientId)` | Sends a binary "message" to a specific client asynchronous.
`public inline bool `[`SendBinaryMessage`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1ac6ddccc7dd4b54d16721d2dca025dc58)`(byte [] messageToSend,string clientId)` | Sends a binary "message" to a specific client synchronous.
`public inline async Task< bool > `[`SendPingMessageAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a7f0eca90a424040685527ac873c31229)`(string messageToSend,string clientId)` | Sends a ping message to all clients asynchronous, can have message.
`public inline bool `[`SendPingMessage`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1ab47f01467513ad98f0d9de69d41e12a5)`(string messageToSend,string clientId)` | Sends a ping message to all clients synchronous, can have message.
`public inline async Task< bool > `[`SendPongMessageAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a20bd2a898b9465f492a5b19c4a8e1021)`(string messageToSend,string clientId)` | Send pong message to all available clients asynchronous, can have message.
`public inline bool `[`SendPongMessage`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1af1f35a19ed0272c0bd02bf51f175b4b7)`(string messageToSend,string clientId)` | Send pong message to all available clients synchronous, can have message.
`public inline async Task< bool > `[`StopClientAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1ad0559ffe3b936e25e202b205fa2931a7)`(string clientId,string reason)` | Stops a connection with a specific client asynchronous. Can provide reason.
`public inline bool `[`StopClient`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a15254218104e0b1a6af5363c7b0810a6)`(string clientId,string reason)` | Stops a connection with a specific client synchronous. Can provide reason.
`public inline async Task< bool > `[`StopAllAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a1bb139b6266636ee732e584926844fdf)`(string reason)` | Stops all connections with all clients asynchronous. Can provide reason.
`public inline bool `[`StopAll`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1ad80184887910735a4caa22b903ee5fd1)`(string reason)` | Stops all connections with all clients synchronous. Can provide reason.

## Members

#### `public inline  `[`SimpleWebSocketServer`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1af3cde755fdb2781292c27174161508ed)`(`[`SimpleWebSocketServerSettings`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings)` settings)` 

Constructor for setting up the Library.

#### Parameters
* `settings` Settings with default values.

#### `public inline  `[`SimpleWebSocketServer`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1adb600b8e26bb7a91c7e8a196de1c3c68)`()` 

Overload constructor for setting up library with default values.

#### `public inline async Task `[`StartServerAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a14730d592f2fdd3278a8df1403ebd672)`()` 

Starts running the server async.

#### `public inline void `[`StartServer`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1ad354c38a3f5583fe213ab913085c320a)`()` 

Starts running the server async.

#### `public inline async Task< bool > `[`SendTextMessageAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1aefe75fd888dea52bd64108dd03abed61)`(string messageToSend,string clientId)` 

Overload method for sending text messages to a specific client, using it's id, asynchronous.

#### Parameters
* `messageToSend` 
* `clientId` 

#### Returns
True when send succesfully.

#### `public inline bool `[`SendTextMessage`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a4ea5479402f769e2e73a8bcc06b654b1)`(string messageToSend,string clientId)` 

Overload method for sending text messages to a specific client, using it's id, synchronous.

#### Parameters
* `messageToSend` 
* `clientId` 

#### Returns
True when send succesfully.

#### `public inline async Task< bool > `[`SendBinaryMessageAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a9d94bdf3e2964c65cafc62a80102a28c)`(byte [] messageToSend,string clientId)` 

Sends a binary "message" to a specific client asynchronous.

#### Parameters
* `messageToSend` Message in binary format (byte array).

* `clientId` Client to send to.

#### Returns
True when succesfully send.

#### `public inline bool `[`SendBinaryMessage`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1ac6ddccc7dd4b54d16721d2dca025dc58)`(byte [] messageToSend,string clientId)` 

Sends a binary "message" to a specific client synchronous.

#### Parameters
* `messageToSend` Message in binary format (byte array).

* `clientId` Client to send to.

#### Returns
True when succesfully send.

#### `public inline async Task< bool > `[`SendPingMessageAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a7f0eca90a424040685527ac873c31229)`(string messageToSend,string clientId)` 

Sends a ping message to all clients asynchronous, can have message.

#### Parameters
* `messageToSend` Possible extra message to send along ping.

* `clientId` Set clientId in case you want to send to a specific client.

#### Returns
True when succesfully send.

#### `public inline bool `[`SendPingMessage`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1ab47f01467513ad98f0d9de69d41e12a5)`(string messageToSend,string clientId)` 

Sends a ping message to all clients synchronous, can have message.

#### Parameters
* `messageToSend` Possible extra message to send along ping.

* `clientId` Set clientId in case you want to send to a specific client.

#### Returns
True when succesfully send.

#### `public inline async Task< bool > `[`SendPongMessageAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a20bd2a898b9465f492a5b19c4a8e1021)`(string messageToSend,string clientId)` 

Send pong message to all available clients asynchronous, can have message.

#### Parameters
* `messageToSend` Possible extra message to send along ping.

* `clientId` Set clientId in case you want to send to a specific client.

#### Returns
True when succesfully send.

#### `public inline bool `[`SendPongMessage`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1af1f35a19ed0272c0bd02bf51f175b4b7)`(string messageToSend,string clientId)` 

Send pong message to all available clients synchronous, can have message.

#### Parameters
* `messageToSend` Possible extra message to send along ping.

* `clientId` Set clientId in case you want to send to a specific client.

#### Returns
True when succesfully send.

#### `public inline async Task< bool > `[`StopClientAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1ad0559ffe3b936e25e202b205fa2931a7)`(string clientId,string reason)` 

Stops a connection with a specific client asynchronous. Can provide reason.

#### Parameters
* `clientId` Specific client to close connection with.

* `reason` Possible reason to close the connection.

#### Returns
True when succesfully closed.

#### `public inline bool `[`StopClient`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a15254218104e0b1a6af5363c7b0810a6)`(string clientId,string reason)` 

Stops a connection with a specific client synchronous. Can provide reason.

#### Parameters
* `clientId` Specific client to close connection with.

* `reason` Possible reason to close the connection.

#### Returns
True when succesfully closed.

#### `public inline async Task< bool > `[`StopAllAsync`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1a1bb139b6266636ee732e584926844fdf)`(string reason)` 

Stops all connections with all clients asynchronous. Can provide reason.

#### Parameters
* `reason` Possible reason to close the connection.

#### Returns
True when succesfully closed.

#### `public inline bool `[`StopAll`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_1ad80184887910735a4caa22b903ee5fd1)`(string reason)` 

Stops all connections with all clients synchronous. Can provide reason.

#### Parameters
* `reason` Possible reason to close the connection.

#### Returns
True when succesfully closed.

# class `SimpleWebSocketServerLibrary::SimpleWebSocketServerSettings` 

Provides settings and default values for the [SimpleWebSocketServer](#class_simple_web_socket_server_library_1_1_simple_web_socket_server) Class.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} List< string > `[`baseUrls`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings_1a75a76b265e2d7b35a6eb33bcbf38efb4) | List with url paths where the websocket server needs to listen to. Default = "";
`{property} int `[`port`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings_1a58a8ef37b983c6697c5a33cd44992fcd) | Port where the server needs to listen to. Default = 80;
`{property} int `[`bufferSize`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings_1a4ef28355e14363a3884552e8b7fb9567) | Buffer size for receiving messages. Default = 4096; (bytes)

## Members

#### `{property} List< string > `[`baseUrls`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings_1a75a76b265e2d7b35a6eb33bcbf38efb4) 

List with url paths where the websocket server needs to listen to. Default = "";

#### `{property} int `[`port`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings_1a58a8ef37b983c6697c5a33cd44992fcd) 

Port where the server needs to listen to. Default = 80;

#### `{property} int `[`bufferSize`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings_1a4ef28355e14363a3884552e8b7fb9567) 

Buffer size for receiving messages. Default = 4096; (bytes)

# class `SimpleWebSocketServerLibrary::WebSocketClientInfo` 

Provides information about a connected client.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} TcpClient `[`client`](#class_simple_web_socket_server_library_1_1_web_socket_client_info_1aba024d83617572017cc840759b251074) | TcpClient containing the socket handler.
`{property} NetworkStream `[`stream`](#class_simple_web_socket_server_library_1_1_web_socket_client_info_1ad157cf2b6174db3ed9ff6e22bec6f854) | NetworkStream containing the socket stream.
`{property} string `[`clientId`](#class_simple_web_socket_server_library_1_1_web_socket_client_info_1acebd7343b1d38251fba57353a82ecf42) | ClientID generated by the server or set by the client.
`{property} string `[`clientBaseUrl`](#class_simple_web_socket_server_library_1_1_web_socket_client_info_1ad63571c277768d4ded702f39abbb0846) | BaseURL client used to connect to.

## Members

#### `{property} TcpClient `[`client`](#class_simple_web_socket_server_library_1_1_web_socket_client_info_1aba024d83617572017cc840759b251074) 

TcpClient containing the socket handler.

#### `{property} NetworkStream `[`stream`](#class_simple_web_socket_server_library_1_1_web_socket_client_info_1ad157cf2b6174db3ed9ff6e22bec6f854) 

NetworkStream containing the socket stream.

#### `{property} string `[`clientId`](#class_simple_web_socket_server_library_1_1_web_socket_client_info_1acebd7343b1d38251fba57353a82ecf42) 

ClientID generated by the server or set by the client.

#### `{property} string `[`clientBaseUrl`](#class_simple_web_socket_server_library_1_1_web_socket_client_info_1ad63571c277768d4ded702f39abbb0846) 

BaseURL client used to connect to.

# class `SimpleWebSocketServerLibrary::WebSocketEventArg` 

```
class SimpleWebSocketServerLibrary::WebSocketEventArg
  : public EventArgs
```  

Contains information about a occured event.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} bool `[`isText`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1ae1619a301983241ee6b8443bcebf6ea0) | Is true when message is a text message.
`{property} bool `[`isBinary`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a5378f4e2ca3458f99d8aea904128f421) | Is true when message is a binairy message.
`{property} bool `[`isClosed`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a9c2010cbe732a5b7ae710378fbe94048) | Is true when a client send a close message.
`{property} bool `[`isOpen`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a1b09e765edfe5540bc860ad274b1c045) | Is true when a client has connected
`{property} bool `[`isPing`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1ae1f43d554e7a6a3a98775d20fecc57c2) | Is true when message from client is a ping message.
`{property} bool `[`isPong`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1ac6a62b7fad9a6026be6e144ff20e9557) | Is true when message from client is a pong message.
`{property} byte [] `[`data`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a5e5ceea142e556d624403fcd496ed388) | Contains the extra data send by a client.
`{property} UInt64 `[`messageLength`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a0b1215c622bb42a4be0dd360d60de6c6) | Message length in bytes.
`{property} string `[`clientId`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1afde3b8e9a9522972a7b5a1b0d09d8dbc) | Client ID set by client or generated by server when connecting to websocket server.
`{property} string `[`clientBaseUrl`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a5881e5179e52593950e4418bf8045372) | Client baseurl used when connecting.
`{property} string `[`errorMessage`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1af8b4dda14c45b976751e8386f99c6dda) | Error message in case an error occurred.

## Members

#### `{property} bool `[`isText`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1ae1619a301983241ee6b8443bcebf6ea0) 

Is true when message is a text message.

#### `{property} bool `[`isBinary`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a5378f4e2ca3458f99d8aea904128f421) 

Is true when message is a binairy message.

#### `{property} bool `[`isClosed`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a9c2010cbe732a5b7ae710378fbe94048) 

Is true when a client send a close message.

#### `{property} bool `[`isOpen`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a1b09e765edfe5540bc860ad274b1c045) 

Is true when a client has connected

#### `{property} bool `[`isPing`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1ae1f43d554e7a6a3a98775d20fecc57c2) 

Is true when message from client is a ping message.

#### `{property} bool `[`isPong`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1ac6a62b7fad9a6026be6e144ff20e9557) 

Is true when message from client is a pong message.

#### `{property} byte [] `[`data`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a5e5ceea142e556d624403fcd496ed388) 

Contains the extra data send by a client.

#### `{property} UInt64 `[`messageLength`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a0b1215c622bb42a4be0dd360d60de6c6) 

Message length in bytes.

#### `{property} string `[`clientId`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1afde3b8e9a9522972a7b5a1b0d09d8dbc) 

Client ID set by client or generated by server when connecting to websocket server.

#### `{property} string `[`clientBaseUrl`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1a5881e5179e52593950e4418bf8045372) 

Client baseurl used when connecting.

#### `{property} string `[`errorMessage`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg_1af8b4dda14c45b976751e8386f99c6dda) 

Error message in case an error occurred.

# class `SimpleWebSocketServerLibrary::WebSocketHandler` 

```
class SimpleWebSocketServerLibrary::WebSocketHandler
  : public SimpleWebSocketServerLibrary.IWebSocketHandler
```  

Class contains handler for handeling multiple websocket clients and hubs.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WebSocketHandler`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1a8ad7420ab67c9b5efd8d0177c2b29fbb)`(int bufferSize)` | Constructor for websocket handler for automatic control of the websocket server.
`public inline async void `[`StartConnection`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1af1639502a8f55f7de93d3faeadc23836)`(TcpClient client,NetworkStream stream,string clientId,string baseUrl)` | Starts a connection given the settings set by caller.
`public inline async Task< bool > `[`StopClient`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1afd81327ed0b0d8889e67a4b1e27103fc)`(string clientId)` | Stops a connection with a specific client.
`public inline async Task< bool > `[`StopClient`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1a6be59982141748825ecc57ae4987045a)`(string clientId,string reason)` | Stops a client while specifying a reason.
`public inline async Task< bool > `[`StopAll`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1a68dc65b346cc9fea02e1f09a92ad4e4c)`()` | Stops all connections.
`public inline async Task< bool > `[`StopAll`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1af142db3171c492c244a97b495190d409)`(string reason)` | Stops all connections and provides a reason to the clients.
`public inline async Task< bool > `[`SendMessage`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1ae821cf55e5272d294a5a43d0e4e9e9d6)`(`[`WebSocketMessageContainer`](#class_simple_web_socket_server_library_1_1_web_socket_message_container)` message,string clientId)` | Send a message to a specific client.
`public inline async Task< bool > `[`SendMessage`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1ae5ca7a502164d75a04f2d092512df591)`(`[`WebSocketMessageContainer`](#class_simple_web_socket_server_library_1_1_web_socket_message_container)` message)` | Sends a message to all connected clients.
`public inline void `[`OnWebsocketEvent`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1a2c4b034d46a7eab4e9ef92233ca0d9b8)`(`[`WebSocketEventArg`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg)` arg)` | WebSocket Server event handler, fires the event.

## Members

#### `public inline  `[`WebSocketHandler`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1a8ad7420ab67c9b5efd8d0177c2b29fbb)`(int bufferSize)` 

Constructor for websocket handler for automatic control of the websocket server.

#### Parameters
* `bufferSize` Sets the receive buffer size, default = 4096 bytes (Messages received larger than buffer will be cut off/incomplete).

#### `public inline async void `[`StartConnection`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1af1639502a8f55f7de93d3faeadc23836)`(TcpClient client,NetworkStream stream,string clientId,string baseUrl)` 

Starts a connection given the settings set by caller.

#### Parameters
* `client` TcpClient socket handler.

* `stream` NetworkStream stream handler.

* `clientId` Id of client.

* `baseUrl` URL path used by client.

#### `public inline async Task< bool > `[`StopClient`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1afd81327ed0b0d8889e67a4b1e27103fc)`(string clientId)` 

Stops a connection with a specific client.

#### Parameters
* `clientId` Id of client of which to stop the connection with.

#### Returns
True on success.

#### `public inline async Task< bool > `[`StopClient`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1a6be59982141748825ecc57ae4987045a)`(string clientId,string reason)` 

Stops a client while specifying a reason.

#### Parameters
* `clientId` Id of client of which to stop the connection with.

* `reason` Reason to send to client.

#### Returns
True on success.

#### `public inline async Task< bool > `[`StopAll`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1a68dc65b346cc9fea02e1f09a92ad4e4c)`()` 

Stops all connections.

#### Returns
True on success.

#### `public inline async Task< bool > `[`StopAll`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1af142db3171c492c244a97b495190d409)`(string reason)` 

Stops all connections and provides a reason to the clients.

#### Parameters
* `reason` Reason for disconnect.

#### Returns
True on success.

#### `public inline async Task< bool > `[`SendMessage`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1ae821cf55e5272d294a5a43d0e4e9e9d6)`(`[`WebSocketMessageContainer`](#class_simple_web_socket_server_library_1_1_web_socket_message_container)` message,string clientId)` 

Send a message to a specific client.

#### Parameters
* `message` Message container containing everything related to the message.

* `clientId` Id of the client to send the message to.

#### Returns
True on success.

#### `public inline async Task< bool > `[`SendMessage`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1ae5ca7a502164d75a04f2d092512df591)`(`[`WebSocketMessageContainer`](#class_simple_web_socket_server_library_1_1_web_socket_message_container)` message)` 

Sends a message to all connected clients.

#### Parameters
* `message` Message container containing everything related to the message.

#### Returns
True on success.

#### `public inline void `[`OnWebsocketEvent`](#class_simple_web_socket_server_library_1_1_web_socket_handler_1a2c4b034d46a7eab4e9ef92233ca0d9b8)`(`[`WebSocketEventArg`](#class_simple_web_socket_server_library_1_1_web_socket_event_arg)` arg)` 

WebSocket Server event handler, fires the event.

#### Parameters
* `arg` Arguments containing event arguments.

# class `SimpleWebSocketServerLibrary::WebSocketHttpServer` 

```
class SimpleWebSocketServerLibrary::WebSocketHttpServer
  : public SimpleWebSocketServerLibrary.IWebSocketHttpServer
```  

Runs the http server where a client needs to connect to.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WebSocketHttpServer`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1a6343673562cefea69afb7c55d5b0d900)`(`[`IWebSocketHandler`](#interface_simple_web_socket_server_library_1_1_i_web_socket_handler)` websocketHandler,`[`SimpleWebSocketServerSettings`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings)` settings)` | Base constructor for setting up a HttpServer to provide the endpoint to where a WebSocket can connect to.
`public inline string `[`CheckIfBaseUrl`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1af10e28d2517b0896ae2d97fac39f1ebc)`(string toCheck)` | Checks if given url path is one of the base paths, it ignores it otherwise.
`public inline string `[`CheckIfCustomIdIsSet`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1a9b2c91bb06f0e5caae43bda181893719)`(string baseUrl,string fullBaseUrl)` | Checks if the url used by the client contains more than the baseurl, which will be used as a customid.
`public inline byte [] `[`GenerateAcceptResponse`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1aaddc48135437ff389dc811ddee477192)`(string webSocketKey)` | Generates the response header for a websocket upgrade.
`public inline async Task `[`RunServer`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1a4c3e38a9fce017d222545c88c322e2ab)`()` | Runs the http server inside a async task.
`public inline void `[`Stop`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1a7cfa82d27780c48a67066b260e414578)`()` | Stops the http server.

## Members

#### `public inline  `[`WebSocketHttpServer`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1a6343673562cefea69afb7c55d5b0d900)`(`[`IWebSocketHandler`](#interface_simple_web_socket_server_library_1_1_i_web_socket_handler)` websocketHandler,`[`SimpleWebSocketServerSettings`](#class_simple_web_socket_server_library_1_1_simple_web_socket_server_settings)` settings)` 

Base constructor for setting up a HttpServer to provide the endpoint to where a WebSocket can connect to.

#### Parameters
* `websocketHandler` WebSocket Handler instance.

* `settings` Settings for the http server.

#### `public inline string `[`CheckIfBaseUrl`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1af10e28d2517b0896ae2d97fac39f1ebc)`(string toCheck)` 

Checks if given url path is one of the base paths, it ignores it otherwise.

#### Parameters
* `toCheck` Path to check.

#### Returns
String with the basepath if given string is the same, otherwise null.

#### `public inline string `[`CheckIfCustomIdIsSet`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1a9b2c91bb06f0e5caae43bda181893719)`(string baseUrl,string fullBaseUrl)` 

Checks if the url used by the client contains more than the baseurl, which will be used as a customid.

#### Parameters
* `baseUrl` 
* `fullBaseUrl` 

#### Returns
string with id if there is one, else null

#### `public inline byte [] `[`GenerateAcceptResponse`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1aaddc48135437ff389dc811ddee477192)`(string webSocketKey)` 

Generates the response header for a websocket upgrade.

#### Parameters
* `webSocketKey` Key from client.

#### Returns
Byte array with response header.

#### `public inline async Task `[`RunServer`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1a4c3e38a9fce017d222545c88c322e2ab)`()` 

Runs the http server inside a async task.

#### Returns

#### `public inline void `[`Stop`](#class_simple_web_socket_server_library_1_1_web_socket_http_server_1a7cfa82d27780c48a67066b260e414578)`()` 

Stops the http server.

# class `SimpleWebSocketServerLibrary::WebSocketMessageContainer` 

Contains information about a websocket client message.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} bool `[`isText`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1a0d340c630f9f0aa968c3ab769d123a08) | Is true when message is a text message.
`{property} bool `[`isBinary`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1ae755138482b14a3fdc1003c8d89b9925) | Is true when message is a binairy message.
`{property} bool `[`isClosed`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1af110b8e8a38b3f8b025abcc403b5074a) | Is true when a client send a close message.
`{property} bool `[`isPing`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1af5408cb3e61e53ae6a428f4a7fc50b9d) | Is true when message from client is a ping message.
`{property} bool `[`isPong`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1a6cf131e019a37135d6054cd8101b8e5a) | Is true when message from client is a pong message.
`{property} byte [] `[`data`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1a9c3e49f9275fadc3dc02c9d58ae65457) | Contains the extra data send by a client.

## Members

#### `{property} bool `[`isText`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1a0d340c630f9f0aa968c3ab769d123a08) 

Is true when message is a text message.

#### `{property} bool `[`isBinary`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1ae755138482b14a3fdc1003c8d89b9925) 

Is true when message is a binairy message.

#### `{property} bool `[`isClosed`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1af110b8e8a38b3f8b025abcc403b5074a) 

Is true when a client send a close message.

#### `{property} bool `[`isPing`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1af5408cb3e61e53ae6a428f4a7fc50b9d) 

Is true when message from client is a ping message.

#### `{property} bool `[`isPong`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1a6cf131e019a37135d6054cd8101b8e5a) 

Is true when message from client is a pong message.

#### `{property} byte [] `[`data`](#class_simple_web_socket_server_library_1_1_web_socket_message_container_1a9c3e49f9275fadc3dc02c9d58ae65457) 

Contains the extra data send by a client.

# class `SimpleWebSocketServerLibrary::WebSocketServer` 

Runs the websocket server to communicate with a client.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WebSocketServer`](#class_simple_web_socket_server_library_1_1_web_socket_server_1a1e41c01052c866d6f24ef19aa39fd0fc)`(`[`WebSocketClientInfo`](#class_simple_web_socket_server_library_1_1_web_socket_client_info)` clientInfo,`[`WebSocketHandler`](#class_simple_web_socket_server_library_1_1_web_socket_handler)` handler,int bufferSize)` | Start a websocket server.
`public inline async Task< bool > `[`SendMessage`](#class_simple_web_socket_server_library_1_1_web_socket_server_1ade3247779a6ab882b524b1ada5937f90)`(`[`WebSocketMessageContainer`](#class_simple_web_socket_server_library_1_1_web_socket_message_container)` message)` | Sends a websocket framed message to the client.
`public inline async Task< bool > `[`StopServer`](#class_simple_web_socket_server_library_1_1_web_socket_server_1a75c59497bfaad1204b46fa2e08c4df23)`(string reason)` | Stops the websocket server and sends over a reason.
`public inline async Task `[`StartServer`](#class_simple_web_socket_server_library_1_1_web_socket_server_1a2b4e4221326fca7776fec8715b7b51a1)`()` | Starts the WebSocket server / connection with the client.

## Members

#### `public inline  `[`WebSocketServer`](#class_simple_web_socket_server_library_1_1_web_socket_server_1a1e41c01052c866d6f24ef19aa39fd0fc)`(`[`WebSocketClientInfo`](#class_simple_web_socket_server_library_1_1_web_socket_client_info)` clientInfo,`[`WebSocketHandler`](#class_simple_web_socket_server_library_1_1_web_socket_handler)` handler,int bufferSize)` 

Start a websocket server.

#### Parameters
* `bufferSize` Sets the receive buffer size, default = 4096

* `clientInfo` Sets the client information.

* `handler` Sets the websocket handler.

#### `public inline async Task< bool > `[`SendMessage`](#class_simple_web_socket_server_library_1_1_web_socket_server_1ade3247779a6ab882b524b1ada5937f90)`(`[`WebSocketMessageContainer`](#class_simple_web_socket_server_library_1_1_web_socket_message_container)` message)` 

Sends a websocket framed message to the client.

#### Parameters
* `message` Message container containing all the information needed for the message.

#### Returns
True on success.

#### `public inline async Task< bool > `[`StopServer`](#class_simple_web_socket_server_library_1_1_web_socket_server_1a75c59497bfaad1204b46fa2e08c4df23)`(string reason)` 

Stops the websocket server and sends over a reason.

#### Parameters
* `reason` Overload parameter for reason. 

#### Returns
True on success.

#### `public inline async Task `[`StartServer`](#class_simple_web_socket_server_library_1_1_web_socket_server_1a2b4e4221326fca7776fec8715b7b51a1)`()` 

Starts the WebSocket server / connection with the client.

#### Returns

Generated by [Moxygen](https://sourcey.com/moxygen)