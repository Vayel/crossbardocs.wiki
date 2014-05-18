# Routers

Common Prefix: `crossbar.node.<NODENAME>.worker.<WORKER_PID>.router`

Procedures

```
start_transport(transport_config) -> transport_index
stop_transport(transport_index) -> -
get_transports() - [{index: transport_index, config: transport_config}]
```

Topics

```
on_transport_start -> {index: transport_index, config: transport_config}
on_transport_stop -> transport_index
```
