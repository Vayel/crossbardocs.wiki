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
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Error** `crossbar.error.already_started`
   * [x] **Error** `crossbar.error.invalid_configuration`
   * [x] **Error** `crossbar.error.cannot_listen`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_manhole_starting`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_manhole_started`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_manhole`
   * [x] **Error** `crossbar.error.not_started`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_manhole_stopping`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_manhole_stopped`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_manhole`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.trigger_gc`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_cpu_affinity`
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Error** `crossbar.error.runtime_error`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.set_cpu_affinity`
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Error** `crossbar.error.runtime_error`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_cpu_affinity_set`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.utcnow`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.started`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.uptime`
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
