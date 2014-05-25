* [ ] `crossbar.node.<node_id>.shutdown`
* [ ] `crossbar.node.<node_id>.get_info`
* [ ] `crossbar.node.<node_id>.get_workers`
* [ ] `crossbar.node.<node_id>.get_worker_log`
* [ ] `crossbar.node.<node_id>.start_router`
* [ ] `crossbar.node.<node_id>.stop_router`
* [ ] `crossbar.node.<node_id>.start_container`
* [ ] `crossbar.node.<node_id>.stop_container`
* [ ] `crossbar.node.<node_id>.start_guest`
* [ ] `crossbar.node.<node_id>.stop_guest`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.get_router_realms`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.start_router_realm`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.stop_router_realm`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.get_router_components`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.start_router_component`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.stop_router_component`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.get_router_transports`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.start_router_transport`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.stop_router_transport`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.get_router_links`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.start_router_link`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.stop_router_link`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.start_manhole`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.stop_manhole`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.get_manhole`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.trigger_gc`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.get_cpu_affinity`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.set_cpu_affinity`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.utcnow`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.started`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.uptime`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.get_pythonpath`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.add_pythonpath`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.get_process_info`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.get_process_stats`
* [ ] `crossbar.node.<node_id>.worker.<worker_id>.set_process_stats_monitoring`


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
