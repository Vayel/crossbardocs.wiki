*Routers* are the core facilities of **Crossbar**.io, responsible for routing WAMP remote procedure calls between *Callers* and *Callees*, as well as routing WAMP publish-subscribe events between *Publishers* and *Subscribers*.

A *Router* is configured as a *Worker* process of `type == "router"`:

```javascript
{
   "controller": {
   },
   "workers": [
      {
         "type": "router",
         "options": {
            // any router options
         },
         "realms": [
            // WAMP realms managed by this router
         ],
         "transports": [
            // WAMP transports run by this router
         ],
         "components": [
            // WAMP app components running side-by-side
            // with this router
         ]
      }
   ]
}
```

For the available `options` with *Routers*, please see

1. [[Native Worker Options|Native Worker Options]]
2. [[Process Environments|Process Environments]]


## Realms

Write me.


## Transports

For a *Router* to be of use, it needs to accept WAMP connections incoming from WAMP *Clients*. Hence, *Routers* are configured with *Transports*.

**Crossbar**.io currently implements the following *Transport* types:

1. `websocket`
2. `rawsocket`
3. `web`
4. `websocket.testee`


## Components

Write me.
