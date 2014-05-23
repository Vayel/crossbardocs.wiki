All node controllers are joining a single management realm for an administrative domain, e.g. realm `megacorp.production`.

Within that management realm, the node controllers register procedures, e.g.

```
crossbar.node.<nodeid>.start_worker({id: 'r123', 'type': 'router', ..})
crossbar.node.<nodeid>.stop_worker(id = 'r123')
```

Native workers then register procedures

```
crossbar.node.<nodeid>.worker.<workerid>.start_transport({id: 't5', ...})
crossbar.node.<nodeid>.worker.<workerid>.stop_transport(id = 't5')
```






```
crossbar.node.1.start_router(1, {...})

crossbar.node.1.router.1.start_realm(1, { ... })

crossbar.node.1.router.1.start_transport(1, { .. transport configuration .. })

crossbar.node.1.router.1.get_transports() -> [{id: 1, .. transport information .. }]

crossbar.node.1.router.1.stop_transport(1)
```


# Workers

**Procedures**

```
start_router(router_options) -> worker_pid
```

## Routers

Common Prefix: `crossbar.node.<NODENAME>.worker.<WORKER_PID>.router`

### Transports

**Procedures**

```
start_transport(transport_config) -> transport_index
stop_transport(transport_index) -> -
get_transports() - [{index: transport_index, config: transport_config}]
```

**Topics**

```
on_transport_start -> {index: transport_index, config: transport_config}
on_transport_stop -> {index: transport_index}
```

# Guests

```
crossbar.node.<NODENAME>.start_guest(guest_config) -> worker_pid
```

