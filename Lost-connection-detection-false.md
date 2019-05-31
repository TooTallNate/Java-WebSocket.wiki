javax.net.ssl.SSLProtocolException: Socket closed
 
error 1006 The connection was closed because the other endpoint 
did not respond with a pong in time. For more information check: 
https://github.com/TooTallNate/Java-WebSocket/wiki/Lost-connection-detection false
	at java.base/sun.security.ssl.Alert.createSSLException(Alert.java:126)
	at java.base/sun.security.ssl.TransportContext.fatal(TransportContext.java:321)
	at java.base/sun.security.ssl.TransportContext.fatal(TransportContext.java:264)
	at java.base/sun.security.ssl.TransportContext.fatal(TransportContext.java:259)
	at java.base/sun.security.ssl.SSLSocketImpl.handleException(SSLSocketImpl.java:1314)
	at java.base/sun.security.ssl.SSLSocketImpl$AppInputStream.read(SSLSocketImpl.java:839)
	at java.base/java.io.InputStream.read(InputStream.java:205)
	at Java.WebSocket@1.3.9/org.java_websocket.client.WebSocketClient.run(WebSocketClient.java:416)
	at java.base/java.lang.Thread.run(Thread.java:834)


Please, this error is of the server ?