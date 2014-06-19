## Introduction

Crossbar.io has a **multi-node** and **multi-process** architecture.

A Crossbar.io **node** is a single instance of the Crossbar.io software running on a single machine. This Crossbar.io node can form a cluster or federated network by connecting to other Crossbar.io nodes on the same, or more often on other machines.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_00.png)

Externally, the cluster will behave like a single instance. While application components connect to specific nodes or are directly hosted by specific nodes, this is transparent from an application point of view: application components are agnostic to how and where they are deployed.

A Crossbar.io node runs from a **node directory**, usually named `./.crossbar`. The node will store it's local configuration, log files or server TLS keys/certificates inside the node directory. A single node directory serves for (internal) data storage of a single node (you cannot run multiple nodes from one and the same node directory).

For example, here is the contents of a typical Crossbar.io node directory:

File | Description
---|---
**`./.crossbar/`** | **Crossbar.io node directory**
`./.crossbar/config.json` | Local node configuration
`./.crossbar/myapp.sock` | A Unix domain socket of a configured *Transport*
`./.crossbar/log` | Log directory
`./.crossbar/log/node.log` | Current log file
`./.crossbar/log/node.log.2014_4_26` | Archived log file
`./.crossbar/cookies.db` | Crossbar.io authentication cookie database
`./.crossbar/dhparam.pem` | TLS Diffie-Hellman server parameter file
`./.crossbar/myserver_key.pem` | TLS key of server
`./.crossbar/myserver_cert.pem` | TLS certificate of server


Crossbar.io has a multi-process architecture where a node controller process spawns and monitors worker processes. Worker types include router, application component host and arbitrary guest processes. The multi-process architecture enables scaling up on multi-core systems and supports secure and robust operation.

## Nodes

Here is the node directory contents of a typical Crossbar.io node:

File | Description
---|---
**`./`** | **Application base directory**
**`./.crossbar/`** | **Crossbar.io node directory**
`./.crossbar/config.json` | Local node configuration
`./.crossbar/myapp.sock` | A Unix domain socket of a Transport
`./.crossbar/log` | Log directory
`./.crossbar/log/node.log` | Current log file
`./.crossbar/log/node.log.2014_4_26` | Archived log file
`./.crossbar/cookies.db` | Authentication cookie database
`./.crossbar/dhparam.pem` | Diffie-Hellman parameter file for TLS
`./.crossbar/myserver_key.pem` | TLS key of server
`./.crossbar/myserver_cert.pem` | TLS certificate of server
**`./hello/`** | **Application module directory**
`./hello/\__init\__.py` | Python module init
`./hello/hello.py` | Backend application component
`./hello/web` | Root directory for serving the app's static Web content
`./hello/web/autobahn.min.js` | 
`./hello/web/index.html` | Frontend application component

## Processes

There are two types of processes running within a **Crossbar**.io node:

 1. *Controller*
 2. *Workers*

The *Controller* is the main process managing, controlling and monitoring a single **Crossbar**.io node. At any point, there is exactly one node *Controller* process running for a given node directory (if the node is started).

*Workers* are processes spawned by **Crossbar**.io to isolate functionality and scale up performance on multi-core systems. *Workers* come in the following flavors:

 * *Native Workers*
     * *Routers*
     * *Containers*
 * *Guest Workers*

*Native Workers* are WAMP *Routers* and WAMP *Containers*. *Routers* provide call and event routing services for applications and provide the core of **Crossbar**.io functionality. *Containers* can host application components written in Python (using [**Autobahn**|Python](https://github.com/tavendo/AutobahnPython)/Twisted).

*Guest Workers* are arbitrary programs spawned and monitored by **Crossbar**.io, usually to run user defined application components written in languages other than Python. E.g. a *Guest* might be a program written in C++ using [**Autobahn**|Cpp](https://github.com/tavendo/AutobahnCpp) or JavaScript using [**Autobahn**|JS](https://github.com/tavendo/AutobahnJS), connecting back to a WAMP router running inside a *Worker*.


## Controller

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

Crossbar.io allows multiple router processes to form a single virtual router. This allows routing to be scaled-up for performance to multiple cores on a SMP machine.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_04.png)

## Scale-out on Multi-node

*Planned Feature*

Crossbar.io allows router processes to *link* to other routers, including routers running on different hosts. This allows routing to be scaled-out for performance, scalability and fault-tolerance to multiple nodes in a cluster or federated system.

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_deployment_05.png)
