Crossbar.io has a multi-process architecture where a node controller process spawns and monitors worker processes. Worker types include router, application component host and arbitrary guest processes. The multi-process architecture enables scaling up on multi-core systems and supports secure and robust operation.

## Nodes

A Crossbar.io node runs from a *node directory*, which contains a node key and configuration file. 

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_01.png)

A node always runs a (single) node controller process. The node controller starts, monitors and stops worker processes. Node worker processes include *Routers*, *Containers* and *Guests*. These are described below.

A node may optionally connect to an uplink management service for remote management and monitoring.

## Routers

A Crossbar.io  node can run multiple types of workers, one of them being *Routers*. Using *Routers* allows to configure Crossbar.io for powerful WAMP routing services.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_02.png)

A *Router* can have multiple *Transports* configured such as WebSocket over TCP or RawSocket over Unix Domain sockets.

A *Router* can also host (native Python) application components ("side-by-side") inside the same worker process. Application components can also be run outside router processes - see below ("component hosts").


## Containers & Guests

Crossbar.io can work as a host for WAMP application components - regardless in which language they are written or under which run-time they run. You can host mixed language or run-time application component sets.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_03.png)

Crossbar.io can host native Python application components in special worker processes called *Containers*. It also can run and monitor application components running under non-Python run-times in special worker processes called *Guests*. In both cases the application components hosted will connect back to a locally running *Router* via fast IPC mechanisms (Unix domain sockets or loopback TCP).

## Scale-up on Multi-core

*Planned Feature*

Crossbar.io allows multiple router processes to form a single virtual router. This allows routing to be scaled-up for performance scalability to multiple cores on a SMP machine.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_04.png)

## Scale-out on Multi-node

*Planned Feature*

Crossbar.io allows router processes to *link* to other routers, including routers running on different hosts. This allows routing to be scaled-out for performance, scalability and fault-tolerance to multiple nodes in a cluster or federated system.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_05.png)
