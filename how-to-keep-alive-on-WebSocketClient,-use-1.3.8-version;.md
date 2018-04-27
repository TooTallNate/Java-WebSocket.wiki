version: 

   <dependency>
      <groupId>org.java-websocket</groupId>
      <artifactId>Java-WebSocket</artifactId>
      <version>1.3.8</version>
    </dependency>


i hava read this wiki: https://github.com/TooTallNate/Java-WebSocket/wiki/Lost-connection-detection;

but this seems could not be used on this version(1.3.8); Yes?

i used this code ,but also was closed;pls help me solve this problem;

         
       WebSocketClient client = null;
        try {
            client = new WebSocketClient(
                    new URI("ws://"+strServer)

            ) {

                @Override
                public void onOpen(ServerHandshake arg0) {
                    logInfo.info("websocket open....");
                }

                @Override
                public void onMessage(String arg0) {
                    logInfo.info("websocket receive msg:"+arg0);

                }

                @Override
                public void onError(Exception arg0) {                    
                    logInfo.error("websocket has error:"+arg0);
                }

                @Override
                public void onClose(int arg0, String arg1, boolean arg2) {
                    logInfo.info("websocket was closed....");
                }

                @Override
                public void onMessage(ByteBuffer bytes) {
                    try {
                        System.out.println(new String(bytes.array(), "utf-8"));
                    } catch (UnsupportedEncodingException e) {
                        e.printStackTrace();
                    }
                }
            };
            client.setConnectionLostTimeout(120);
            client.connect();
            client.sendPing();


        }
        catch (Exception ex){
            Cat.logError(ex);
        }
