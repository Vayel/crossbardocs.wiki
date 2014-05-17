An **Endpoint** describes the physical network connection over which a **Transport** should run.

Hence, **Transports** run over **Endpoints**, either listening endpoints (like for router transports) or connecting endpoints (for application components or adapters connecting to routers).

## TCP Endpoints

TCP *Endpoints* come in two flavors: listening and connecting *Endpoints*.

A listening TCP *Endpoint* accepts incoming connections over TCP (or TLS) from clients. A connecting TCP *Endpoint* establishes a connection over TCP (or TLS) to a server.

For example, here is an *Endpoint* that is listening on TCP port 8080 (on all network interfaces):

```javascript
"endpoint": {
   "type": "tcp",
   "port": 8080
}
```

TCP listening *Endpoints* can be configured using the following parameters:

Option | Description
-----|------
**`type`** | must be `"tcp"` (*required*)
**`port`** | the TCP port to listen on (*required*)
**`interface`** | optional interface to listen on, e.g. `127.0.0.1` to only listen on IPv4 loopback
**`backlog`** | optional accept queue depth of listening endpoints (default: **50**)
**`tls`** | optional endpoint TLS configuration ()

Here is an *Endpoint* that is connecting over TCP to `localhost` on port 8080:

```javascript
"endpoint": {
   "type": "tcp",
   "host": "localhost",
   "port": 8080
}
```

TCP connecting *Endpoints* can be configured using the following parameters:

Option | Description
-----|------
**`type`** | must be `"tcp"` (*required*)
**`host`** | the host IP or hostname to connect to (*required*)
**`port`** | the TCP port to connect to (*required*)
**`timeout`** | optional connection timeout in seconds (default: **10**)
**`tls`** | optional endpoint TLS configuration

## Unix Domain Sockets

Unix domain socket *Endpoints* come in two flavors: listening and connecting *Endpoints*.

A listening Unix domain socket *Endpoint* accepts incoming connections over a Unix domain socket from clients. A connecting Unix domain socket *Endpoint* establishes a connection a Unix domain socket to a server.

For example, here is an *Endpoint* that is listening on Unix domain socket `/tmp/socket1`:

```javascript
"endpoint": {
   "type": "unix",
   "path": "/tmp/socket1"
}
```

Unix domain socket listening *Endpoints* can be configured using the following parameters:

Option | Description
-----|------
**`type`** | must be `"unix"` (*required*)
**`path`** | absolute or relative path (relative to node directory) of Unix domain socket (*required*)
**`backlog`** | optional accept queue depth of listening endpoints (default: **50**)

Here is an *Endpoint* that is connecting over Unix domain socket `/tmp/socket1`:

```javascript
"endpoint": {
   "type": "unix",
   "path": "/tmp/socket1"
}
```

Unix domain socket *Endpoints* can be configured using the following parameters:

Option | Description
-----|------
**`type`** | must be `"unix"` (*required*)
**`path`** | absolute or relative path (relative to node directory) of Unix domain socket (*required*)
**`timeout`** | optional connection timeout in seconds (default: **10**)
