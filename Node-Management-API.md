The node management router running inside the *Controller* of a **Crossbar**.io node can be accessed via WAMP. For this, you need to start a *Transport*:

```javascript
{
   "controller": {
      "transport": {
         "type": "websocket",
         "endpoint": {
            "type": "tcp",
            "port": 9000
         }
      }
   },
   "workers": [
   ]
}
```
# API Definition

## Controller

* [ ] **Event** `crossbar.on_node_ready`
* [ ] **Procedure** `crossbar.node.<node_id>.get_info`
* [x] **Procedure** `crossbar.node.<node_id>.shutdown`

### Worker Information

* [ ] **Procedure** `crossbar.node.<node_id>.get_workers`
* [ ] **Procedure** `crossbar.node.<node_id>.get_worker_log`

### Worker Control

* [ ] **Procedure** `crossbar.node.<node_id>.start_router`
* [ ] **Procedure** `crossbar.node.<node_id>.stop_router`
* [ ] **Procedure** `crossbar.node.<node_id>.start_container`
* [ ] **Procedure** `crossbar.node.<node_id>.stop_container`
* [ ] **Procedure** `crossbar.node.<node_id>.start_guest`
* [ ] **Procedure** `crossbar.node.<node_id>.stop_guest`

### Basic

* [x] **Procedure** `crossbar.node.<node_id>.utcnow`
* [x] **Procedure** `crossbar.node.<node_id>.started`
* [x] **Procedure** `crossbar.node.<node_id>.uptime`

### Python

#### GC

* [x] **Procedure** `crossbar.node.<node_id>.trigger_gc`

### Process Monitoring

#### Process Information

* [x] **Procedure** `crossbar.node.<node_id>.get_process_info`
   * [x] **Error** `crossbar.error.feature_unavailable`

#### Process Statistics

* [x] **Procedure** `crossbar.node.<node_id>.get_process_stats`
   * [x] **Error** `crossbar.error.feature_unavailable`
* [x] **Procedure** `crossbar.node.<node_id>.set_process_stats_monitoring`
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Event** `crossbar.node.<node_id>.on_process_stats_monitoring_set`
   * [x] **Event** `crossbar.node.<node_id>.on_process_stats`

### Manhole

* [x] **Procedure** `crossbar.node.<node_id>.start_manhole`
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Error** `crossbar.error.already_started`
   * [x] **Error** `crossbar.error.invalid_configuration`
   * [x] **Error** `crossbar.error.cannot_listen`
   * [x] **Event** `crossbar.node.<node_id>.on_manhole_starting`
   * [x] **Event** `crossbar.node.<node_id>.on_manhole_started`
* [x] **Procedure** `crossbar.node.<node_id>.stop_manhole`
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Error** `crossbar.error.not_started`
   * [x] **Event** `crossbar.node.<node_id>.on_manhole_stopping`
   * [x] **Event** `crossbar.node.<node_id>.on_manhole_stopped`
* [x] **Procedure** `crossbar.node.<node_id>.get_manhole`
   * [x] **Error** `crossbar.error.feature_unavailable`

## Native Workers

* [x] **Event** `crossbar.node.<node_id>.on_worker_ready`

### Basic

* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.utcnow`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.started`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.uptime`

### Python

#### GC

* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.trigger_gc`

#### Python Path

* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_pythonpath`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.add_pythonpath`
   * [x] **Error** `crossbar.error.invalid_argument`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_pythonpath_add`

### Process Monitoring

#### Process Information

* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_process_info`
   * [x] **Error** `crossbar.error.feature_unavailable`

#### Process Statistics

* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_process_stats`
   * [x] **Error** `crossbar.error.feature_unavailable`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.set_process_stats_monitoring`
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_process_stats_monitoring_set`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_process_stats`

### Process Control

#### CPU Affinity

* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_cpu_affinity`
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Error** `crossbar.error.runtime_error`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.set_cpu_affinity`
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Error** `crossbar.error.runtime_error`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_cpu_affinity_set`

### Manhole

* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_manhole`
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Error** `crossbar.error.already_started`
   * [x] **Error** `crossbar.error.invalid_configuration`
   * [x] **Error** `crossbar.error.cannot_listen`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_manhole_starting`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_manhole_started`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_manhole`
   * [x] **Error** `crossbar.error.feature_unavailable`
   * [x] **Error** `crossbar.error.not_started`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_manhole_stopping`
   * [x] **Event** `crossbar.node.<node_id>.worker.<worker_id>.on_manhole_stopped`
* [x] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_manhole`
   * [x] **Error** `crossbar.error.feature_unavailable`

## Routers

### Realms

* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_router_realms`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_router_realm`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_router_realm`

### Components

* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_router_components`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_router_component`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_router_component`

### Transports

* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_router_transports`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_router_transport`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_router_transport`

### Links

* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_router_links`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_router_link`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_router_link`


## Containers

### Components

* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.get_container_components`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.start_container_component`
* [ ] **Procedure** `crossbar.node.<node_id>.worker.<worker_id>.stop_container_component`
