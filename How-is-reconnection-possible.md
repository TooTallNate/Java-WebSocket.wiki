How is reconnection possible ?


   wsc = new WebSocketClient( URI.create("wss://frontend.binaryws.com/websockets/v3?l=en&app_id=" + app_id) ) {
        
	    @Override
	    public void onMessage( String message ) {
                   ...
	    }
            
           
	    @Override
	    public void onOpen( ServerHandshake handshake ) {
                ...
	    }

	    @Override
	    public void onClose( int code, String reason, boolean remote ) {                
               System.out.println( "error " + code + " " + reason + " " + remote);              
               reconnect();  // <-- error same Thread
                             // I variable wsc for work into methods 
                             // What is your suggestion to solve this problem ? 
                             // Thank's 
	    }

	    @Override
	    public void onError( Exception ex ) {
               ex.printStackTrace();
	    }
	};
        
        
        wsc.connect();