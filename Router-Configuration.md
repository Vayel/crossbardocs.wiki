*Routers* are the core routing facilities of **Crossbar**.io responsible for routing WAMP remote procedure calls between *Callers* and *Callees*, as well as routing WAMP publish-subscribe events between *Publishers* and *Subscribers*.

A *Router* is configured as a *Module* running inside a *Worker* process:

```javascript
{
   "processes": [
      {
         "type": "worker",
         "options": {
            ...
         },
         "modules": [
            {
               "type": "router",
               "realms": {...},
               "transports": [...]
            }
         ]
      }
   ]
}
```

## Realms

Write me.

## Transports

For a *Router* to be of use, it needs to accept WAMP connections incoming from WAMP *Clients*. Hence, *Routers* are configured with *Transports*.

Here is an example for a WAMP-over-WebSocket *Transport*:

```javascript
{
   "type": "websocket",
   "endpoint": {
      "type": "tcp",
      "port": 8080
   }
}
```

**Crossbar**.io currently implements the following *Transport* types:

1. `websocket`
2. `rawsocket`
3. `web`
4. `websocket.testee`

### RawSocket Transports

RawSocket *Transports* implement WAMP-over-RawSocket and support TCP/TLS as well as Unix domain socket, each combined with the following serializations:

 * JSON
 * MsgPack

Here is an example *Transport* that will run WAMP-over-RawSocket on a Unix domain socket using MsgPack serialization:

```javascript
{
   "type": "rawsocket",
   "serializer": "msgpack",
   "endpoint": {
      "type": "unix",
      "path": "/tmp/mysocket1"
   }
}
```

RawSocket *Transports* are configured using the following parameters:

Option | Description
-----|------
**`type`** | must be `"rawsocket"` (*required*)
**`serializer`** | the serializer to use - currently one of [`json`, `msgpack`] (*required*)
**`endpoint`** | the (listening) *Endpoint* (*required*). See [[here|Endpoints]]
