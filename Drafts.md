Drafts
===============

## Basics ##

The websocket protocol evolved since 2009. The different specifications have different features which are incompatible with each other.<br>
For every protocol version that affects the way bytes are transfered there is a corresponding class derived from `Draft`. So the protocol versions implementaions will be referenced to as drafts from now onwards.<br>
The `WebSocketServer` detects any draft of a connecting client by default.<br>
The `WebSocketClient` on the other hand is the one who initiates the connection and therefore has to decide which draft to use.

## Draft17 ##
`Draft17` implements [Hybi 17](http://tools.ietf.org/id/draft-ietf-hybi-thewebsocketprotocol-17.txt)/[RFC 6455](http://tools.ietf.org/html/rfc6455) and is currently supported by **Chrome16+** and **IE10**.<br>
Since this protocol version made it into a RFC is is expected to last longer then some month.<br>
Sooner or later most/all browsers will probably upgrade to support this draft...

## Draft10 ##
`Draft10` implements [Hybi 10](http://tools.ietf.org/id/draft-ietf-hybi-thewebsocketprotocol-10.txt).
This draft is supported by and **Chrome15** and **Firefox6-9**.

## Draft75 & Draft76 ##
`Draft75` and `Draft76` implement [Hixie 75](http://tools.ietf.org/id/draft-hixie-thewebsocketprotocol-75.txt) and [Hixie 76](http://tools.ietf.org/id/draft-hixie-thewebsocketprotocol-76.txt).<br>
You should no longer relay on these drafts since they are very deprecated and not supported by current browsers! [Why chrome dropped websocket backwards compatibility](http://blog.chromium.org/2011/08/new-websocket-protocol-secure-and.html).