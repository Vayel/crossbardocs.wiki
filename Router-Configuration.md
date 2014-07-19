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
            // WAMP app components running side-by-side with this router
         ]
      }
   ]
}
```

For the available `options` with *Routers*, please see

* [[Native Worker Options]]
* [[Process Environments]]

For configuration of `realms`, `transports` and `components`, have a look here 

* [[Router Realms]]
* [[Router Transports]]
* [[Router Components]]
