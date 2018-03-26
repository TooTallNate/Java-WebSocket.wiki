# Interesting wiki pages which might help you
* [I am having problems with secure websockets (wss). What should I do?](https://github.com/TooTallNate/Java-WebSocket/wiki/FAQ:-Secure-WebSockets)
* [How can I enable SO_REUSEADDR?](https://github.com/TooTallNate/Java-WebSocket/wiki/Enable-SO_REUSEADDR)
* [How can I enable TCP_NODELAY?](https://github.com/TooTallNate/Java-WebSocket/wiki/Enable-TCP_NODELAY)
* [How can I attach custom data to a WebSocket?](https://github.com/TooTallNate/Java-WebSocket/wiki/Attaching-data)
* [How can I reject a handshake as a server?](https://github.com/TooTallNate/Java-WebSocket/wiki/Rejecting-a-handshake)
* [How can I use a Sec-WebSocket-Protocol?](https://github.com/TooTallNate/Java-WebSocket/wiki/Specifing-a-Sec-WebSocket-Protocol)


# Question overview
* [I'm getting the exception `WebsocketNotConnectedException`. What should I do?](#im-getting-the-exception-websocketnotconnectedexception-what-should-i-do)
* [How can I add additional headers to my WebSocketClient connection?](#how-can-i-add-additional-headers-to-my-websocketclient-connection)
* [How can I add additional headers to my WebSocketServer response?](#how-can-i-add-additional-headers-to-my-websocketserver-response)
* [How can I get a specific header in my WebSocketClient?](#how-can-i-get-a-specific-header-in-my-websocketclient)
* [How can I get a specific header in my WebSocketServer?](#how-can-i-get-a-specific-header-in-my-websocketserver)

# Questions
#### I'm getting the exception `WebsocketNotConnectedException`. What should I do?

This exception indicates that the connection is not yet established. Due to that reason you are not allowed to send any message to the other endpoint.
You can do one of two things to avoid this exception:
1. Check, if the connection is open and ready to send messages with `isOpen()` 
2. Use the blocking method `connectBlocking()`, which is blocking till a connection is established (or an error occurred)

#### How can I add additional headers to my WebSocketClient connection?

You can add additional headers (like `Origin` or `Cookie`) to your handshake, please check out this example [here](https://github.com/TooTallNate/Java-WebSocket/blob/master/src/main/example/CustomHeaderClientExample.java).

#### How can I add additional headers to my WebSocketServer response?

You can add additional headers (like `Access-Control-Allow-Origin`) to your handshake, please check out this example [here](https://github.com/TooTallNate/Java-WebSocket/blob/master/src/main/example/ServerAdditionalHeaderExample.java).

#### How can I get a specific header in my WebSocketClient?
When `onOpen` is called, the complete handshake received from the server is included in the `ServerHandshake` argument.
```java
public void onOpen( ServerHandshake handshake ) {
	if (!handshake.hasFieldValue( "Server" )) {
		return;
	}
	String server = handshake.getFieldValue( "Server" );
}
```
#### How can I get a specific header in my WebSocketServer?
When `onOpen` is called, the complete handshake received from the client is included in the `ClientHandshake` argument.
```java
public void onOpen( WebSocket conn, ClientHandshake handshake ) {
	if (!handshake.hasFieldValue( "Cookie" )) {
		return;
	}
	String cookie = handshake.getFieldValue( "Cookie" );
}
```