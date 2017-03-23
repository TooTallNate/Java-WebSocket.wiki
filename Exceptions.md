# Overview
All exceptions are serializable.

### IncompleteHandshakeException
`IncompleteHandshakeException` is a subclass of `RuntimeException`.

This exception indicates that a incomplete handshake was recieved.

### InvalidDataException
`InvalidDataException` is a subclass of `Exception`.

This exception indicates that a invalid data was recieved.

### InvalidFrameException
`InvalidFrameException` is a subclass of `InvalidDataException`.

This exception indicates that a invalid frame was recieved.
It includes a close code with the value of `1002` indicating that an endpoint is terminating the connection due to a protocol error.

### InvalidHandshakeException
`InvalidHandshakeException` is a subclass of `InvalidDataException`

This exception indicates that a invalid handshake was recieved.
It includes a close code with the value of `1002` indicating that an endpoint is terminating the connection due to a protocol error.

### LimitExedeedException
`LimitExedeedException` is a subclass of `InvalidDataException`.

This exception indicates that the message limited was exedeeded.
It includes a close code with the value of `1009` indicating that an endpoint is terminating the connection because it has received a message which is too big for it to process.

### NotSendableException
`NotSendableException` is a subclass of `RuntimeException`.

This exception indicates that the frame payload is not sendable.
A frame payload is often not sendable because there was a `InvalidDataException`.

### WebsocketNotConnectedException
`WebsocketNotConnectedException` is a subclass of `RuntimeException`.

This exception indicates that the current websocket connection is not yet connected.
Not yet connected means in this case that the connection is not in the `READYSTATE` `OPEN`.
