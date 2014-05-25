# Nodes

* [x] **Procedure** `crossbar.node.<node_id>.shutdown`
* [ ] **Procedure** `crossbar.node.<node_id>.get_info`
* [ ] **Procedure** `crossbar.node.<node_id>.get_workers`
* [ ] **Procedure** `crossbar.node.<node_id>.get_worker_log`
* [ ] **Procedure** `crossbar.node.<node_id>.start_router`
* [ ] **Procedure** `crossbar.node.<node_id>.stop_router`
* [ ] **Procedure** `crossbar.node.<node_id>.start_container`
* [ ] **Procedure** `crossbar.node.<node_id>.stop_container`
* [ ] **Procedure** `crossbar.node.<node_id>.start_guest`
* [ ] **Procedure** `crossbar.node.<node_id>.stop_guest`

## Workers (Native)

* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_manhole`
   * [x] **Error** `crossbar.**Error**.feature_unavailable`
   * [x] **Error** `crossbar.**Error**.already_started`
   * [x] **Error** `crossbar.**Error**.invalid_configuration`
   * [x] **Error** `crossbar.**Error**.cannot_listen`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_manhole_starting`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_manhole_started`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_manhole`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_manhole`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.trigger_gc`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_cpu_affinity`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.set_cpu_affinity`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.utcnow`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.started`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.uptime`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_pythonpath`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.add_pythonpath`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_process_info`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_process_stats`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.set_process_stats_monitoring`

### Routers

* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_router_realms`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_router_realm`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_router_realm`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_router_components`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_router_component`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_router_component`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_router_transports`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_router_transport`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_router_transport`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_router_links`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_router_link`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_router_link`

### Containers
