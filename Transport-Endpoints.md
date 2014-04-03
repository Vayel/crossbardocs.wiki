An **Endpoint** describes the physical network connection over which a **Transport** should run.

Hence, **Transports** run over **Endpoints**, either listening endpoints (like for router transports) or connecting endpoints (for application components or adapters connecting to routers).

## TCP Endpoints

**TCP Endpoints** can be used for both listening and connecting endpoints.

For example, here is a **WebSocket Transport** that is listening on TCP/8080:

```javascript
"transports": [
   {
      "type": "websocket",
      "endpoint": {
         "type": "tcp",
         "port": 8080
      }
   }
]
```

**Listening Endpoint Parameters:**

Option | Description
-----|------
**`type`** | must be `"tcp"` (*required*)
**`port`** | the TCP port to listen on (*required*)
**`interface`** | optional interface to listen on, e.g. `127.0.0.1` to only listen on IPv4 loopback
**`backlog`** | optional accept queue depth of listening endpoints (default: **50**)
**`tls`** | optional endpoint TLS configuration

**Connecting Endpoint Parameters:**

Option | Description
-----|------
**`type`** | must be `"tcp"` (*required*)
**`host`** | the host IP or hostname to connect to (*required*)
**`port`** | the TCP port to connect to (*required*)
**`timeout`** | optional connection timeout in seconds (default: **10**)
**`tls`** | optional endpoint TLS configuration

## Unix Domain Sockets

**Unix Domain Socket Endpoints** can be used for both listening and connecting endpoints.

For example, here is a **WebSocket Transport** that is listening on Unix domain socket `/tmp/socket1`:

```javascript
"transports": [
   {
      "type": "websocket",
      "endpoint": {
         "type": "unix",
         "path": "/tmp/socket1"
      }
   }
]
```

**Listening Endpoint Parameters:**

Option | Description
-----|------
**`type`** | must be `"unix"` (*required*)
**`path`** | absolute or relative path (relative to node directory) of Unix domain socket (*required*)
**`backlog`** | optional accept queue depth of listening endpoints (default: **50**)

**Connecting Endpoint Parameters:**

Option | Description
-----|------
**`type`** | must be `"unix"` (*required*)
**`path`** | absolute or relative path (relative to node directory) of Unix domain socket (*required*)
**`timeout`** | optional connection timeout in seconds (default: **10**)
