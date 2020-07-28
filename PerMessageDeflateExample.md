###Introduction###
Enable the extension with reference to both a server and client example as follow:
[PerMessageDeflateExample](https://github.com/TooTallNate/Java-WebSocket/blob/master/src/main/example/PerMessageDeflateExample.java)<b>

###How does it work###
[WebSocket Per-Message Compression Extension](https://tools.ietf.org/html/rfc7692#section-4)<b>

[Extension Negotiation](https://tools.ietf.org/html/rfc7692#section-5)

###Example###
1.1  DeflateClient: <b> 
    
```
private static final Draft perMessageDeflateDraft = new Draft_6455(new PerMessageDeflateExtension());  
    private static class DeflateClient extends WebSocketClient { 
        public DeflateClient() throws URISyntaxException {
            super(new URI("ws://localhost:" + PORT), perMessageDeflateDraft);
        }
```

1.2  DefalteServer：<b> 
    
```
private static class DeflateServer extends WebSocketServer {
        public DeflateServer() { 
            super(new InetSocketAddress(PORT), Collections.singletonList(perMessageDeflateDraft));
        }
```

