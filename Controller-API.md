All node controllers are joining a single management realm for an administrative domain, e.g. realm `megacorp.production`.

Within that management realm, the node controllers register procedures, e.g.

```
crossbar.node.<node_id>.start_guest(<worker_id>, <guest_config>)
crossbar.node.<node_id>.start_router(<worker_id>, <router_options>)
crossbar.node.<node_id>.start_container(<worker_id>, <container_options>)

crossbar.node.<node_id>.stop_guest(<worker_id>)
crossbar.node.<node_id>.stop_router(<worker_id>)
crossbar.node.<node_id>.stop_container(<worker_id>)
```

Native workers then register procedures

```
crossbar.node.<node_id>.worker.<worker_id>.start_transport(<transport_id>, <transport_config>)
crossbar.node.<node_id>.worker.<worker_id>.stop_transport(<transport_id>)
```
