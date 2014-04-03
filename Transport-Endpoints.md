An **Endpoint** describes the physical network connection over which a **Transport** should run.

Hence, **Transports** run over **Endpoints**, either listening endpoints (like for router transports) or connecting endpoints (for application components or adapters connecting to routers).

## TCP Endpoints

**TCP Endpoints** can be used for both listening and connecting endpoints.

Option | Description
--|--
**`type`** | must be `"tcp"` (*required*)
**`port`** | the TCP port to listen on (*required*)
**`interface`** | optional interface to listen on, e.g. `127.0.0.1` to only listen on IPv4 loopback
**`backlog`** | optional accept queue depth of listening endpoints (default: **50**)
**`tls`** | optional endpoint TLS configuration

## Unix Domain Sockets

**Unix Domain Socket Endpoints** can be used for both listening and connecting endpoints.

Option | Description
--|--
**`type`** | must be `"unix"` (*required*)
**`path`** | absolute or relative path (relative to node directory) of Unix domain socket (*required*)
**`backlog`** | optional accept queue depth of listening endpoints (default: **50**)
