## Nodes

A Crossbar.io node runs from a *node directory*, which contains a node key and configuration file. A node always runs a (single) node controller process. The node controller starts, monitors and stops worker processes. A node may connect to an uplink management service for remote management and monitoring.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_01.png)

## Routers

A Crossbar.io  node can run multiple types of workers, one of them being *routers*. Using *Routers* allows to configure Crossbar.io for powerful WAMP routing services. A Router can have multiple *Transports* configured such as WebSocket over TCP or RawSocket over Unix Domain sockets.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_02.png)

## Component Hosts

Crossbar.io can work as a host for WAMP application components - regardless in which language they are written or under which run-time they run. You can host mixed language or run-time application component sets.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_03.png)

## Scale-up on Multi-core

*Planned Feature*

Crossbar.io allows multiple router processes to form a single virtual router. This allows routing to be scaled-up for performance scalability to multiple cores on a SMP machine.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_04.png)

## Scale-out on Multi-node

*Planned Feature*

Crossbar.io allows router processes to *link* to other routers, including routers running on different hosts. This allows routing to be scaled-out for performance, scalability and fault-tolerance to multiple nodes in a cluster or federated system.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_05.png)
