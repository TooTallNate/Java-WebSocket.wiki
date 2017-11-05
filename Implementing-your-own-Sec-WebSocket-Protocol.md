## Introduction

As specified in [RFC 6455](https://tools.ietf.org/html/rfc6455#section-11.3.4) it is possible to define your own subprotocol for your websocket connection.

Right now this project intentionally does not support subprotocols out of the box.

But you can implement your own draft which supports a specific subprotocol.

## Example

The following example shows how to implement a subprotocol for RFC 6455, in this case `ocpp1.6`.

**Warning: The specification allows that the client sends multiple subprotocols and the server has to return the subprotocol which he will use for this connection. This example does only check for one subprotocol!**

```java
package org.java_websocket.drafts;

import org.java_websocket.exceptions.InvalidHandshakeException;
import org.java_websocket.handshake.*;

public class Draft_OCPP16 extends Draft_6455 {

    @Override
    public HandshakeState acceptHandshakeAsServer(ClientHandshake handshakedata) throws InvalidHandshakeException {
        if (super.acceptHandshakeAsServer(handshakedata) == HandshakeState.NOT_MATCHED)
            return HandshakeState.NOT_MATCHED;

        if (!handshakedata.hasFieldValue("Sec-WebSocket-Protocol"))
            return HandshakeState.NOT_MATCHED;

        if (handshakedata.getFieldValue("Sec-WebSocket-Protocol").equalsIgnoreCase("ocpp1.6")) {
            return HandshakeState.MATCHED;
        } else {
            return HandshakeState.NOT_MATCHED;
        }
    }

    @Override
    public HandshakeState acceptHandshakeAsClient(ClientHandshake request, ServerHandshake response) throws InvalidHandshakeException {
        if (super.acceptHandshakeAsClient(request, response) == HandshakeState.NOT_MATCHED)
            return HandshakeState.NOT_MATCHED;

        if (!request.hasFieldValue("Sec-WebSocket-Protocol"))
            return HandshakeState.NOT_MATCHED;

        if (request.getFieldValue("Sec-WebSocket-Protocol").equalsIgnoreCase("ocpp1.6"))
            return HandshakeState.MATCHED;
        return HandshakeState.NOT_MATCHED;
    }

    @Override
    public ClientHandshakeBuilder postProcessHandshakeRequestAsClient(ClientHandshakeBuilder request) {
        super.postProcessHandshakeRequestAsClient(request);
        request.put("Sec-WebSocket-Protocol", "ocpp1.6");
        return request;
    }

    @Override
    public HandshakeBuilder postProcessHandshakeResponseAsServer(ClientHandshake request, ServerHandshakeBuilder response) throws InvalidHandshakeException {
        HandshakeBuilder result = super.postProcessHandshakeResponseAsServer(request, response);
        result.put("Sec-WebSocket-Protocol", "ocpp1.6");
        return result;
    }

    @Override
    public Draft copyInstance() {
        return new Draft_OCPP16();
    }
}
```
