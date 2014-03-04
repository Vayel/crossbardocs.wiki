WebSocket already has significant lower overhead than HTTP, Comet or REST based solutions.

On the other hand, WAMP, which uses JSON or MsgPack for serialization, still has some potential for compression (in particular JSON).

The WebSocket protocol allows for extensions, and with [permessage-deflate](https://tools.ietf.org/html/draft-ietf-hybi-permessage-compression), there is an upcoming compression extension for WebSocket. Here is a good [overview article](http://www.igvita.com/2013/11/27/configuring-and-optimizing-websocket-compression/).

WebSocket compression compresses the payload of WebSocket messages, and **permessage-deflate** is fully supported by **Crossbar**.io.

Here is how you enable WebSocket compression on a WebSocket transport:

```javascript
{
   "type": "websocket",
   "endpoint": "tcp:9000",
   "url": "ws://localhost:9000",
   "options": {
      "compression": {
         "deflate": {
         }
      }
   }
}
```

The compression configuration has a couple of options:

```javascript
{
   "type": "websocket",
   "endpoint": "tcp:9000",
   "url": "ws://localhost:9000",
   "options": {
      "compression": {
         "deflate": {
            "request_no_context_takeover": true,
            "request_max_window_bits": 12,
            "no_context_takeover": true,
            "max_window_bits": 12,
            "memory_level": 5
         }
      }
   }
}
```

where

 * `request_no_context_takeover`: request the client to not takeover compression context from message to message
 * `request_max_window_bits`: request the client to use a maximum compression window size of this many bits. Permissible values are 8 .. 15
 * `no_context_takeover`: while sending, do not takeover compression context from message to message
 * `max_window_bits`: while sending, use a maximum compression window size of this many bits. Permissible values are 8 .. 15
 * `memory_level`: while sending, limit memory consumption to this level. Permissible values are 1 .. 9

Here is how the WebSocket opening handshake will look like with above parameters (Chrome as client):

![](https://github.com/crossbario/crossbar/raw/master/docs/shots/ws_compr1.png)