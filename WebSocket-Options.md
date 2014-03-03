**Crossbar**.io is built on an advanced and pretty complete WebSocket implementation that exposes a number of options and tunables you might be interested in.

To set options on a WebSocket transport, here is an example:

```javascript
{
   "type": "websocket",
   "endpoint": "tcp:8080",
   "url": "ws://localhost:8080",
   "options": {
      "enable_webstatus": false
   }
}
```

Above will run a WebSocket transport, but disable the automatic rendering of a server status page when the WebSocket server is accessed from a regular Web client that does not upgrade to WebSocket.

The available options are:

 * `external_port`: Optionally, the external visible port this factory will be reachable under (i.e. when running behind a L2/L3 forwarding device).
 * `enable_hixie76`: Enable Hixie-76 version of WebSocket (an outdated, insecure version).
 * `enable_hybi10`: Enable Hybi-10 version of WebSocket (an intermediary spec).
 * `enable_rfc6455`: Enable RFC6455 version of WebSocket (the final spec).
 * `enable_webstatus`: Enable the WebSocket server's status rendering page.
 * `validate_utf8`: Validate incoming WebSocket text messages for UTF8 conformance.
 * `mask_server_frames`: Mask server-sent WebSocket frames.
 * `require_masked_client_frames`: Require all WebSocket frames received to be masked.
 * `apply_mask`: Actually apply WebSocket masking (both in- and outgoing).
 * `max_frame_size`: Maximum size in bytes of WebSocket frames allowed or 0 to allow any size.
 * `max_message_size`: Maximum size in bytes of WebSocket messages allowed or 0 to allow any size.
 * `auto_fragment_size`: Automatically outgoing WebSocket messages into WebSocket fragments of specified size in bytes.
 * `fail_by_drop`: On sever errors (like WebSocket protocol violations), brutally drop the TCP connection instead of performing a full WebSocket closing handshake.
 * `echo_close_codereason`:  During a WebSocket closing handshake initiated by a peer, echo the peer's close code and reason.
 * `open_handshake_timeout`: WebSocket opening handshake timeout or 0 to disable.
 * `close_handshake_timeout`: WebSocket clsoing handshake timeout or 0 to disable.
 * `tcp_nodelay`: Disable the Nagle algorithm.
