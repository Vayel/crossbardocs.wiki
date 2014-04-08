There are three types of process running within a **Crossbar**.io node:

 1. **Node Controller** (exactly one)
 2. **Node Worker** (zero or more)
 3. **Node Guest** (zero or more)

The **Node Controller** is the main process managing and controlling a single **Crossbar**.io node. At any point, there is exactly one node controller process running on a given node directory.

**Node Workers** are **Crossbar**.io worker processes spawned to isolate functionality and scale up performance on multi-core systems. Node Workers can run WAMP routers and host WAMP application components written in Python (using [**Autobahn**|Python](https://github.com/tavendo/AutobahnPython)/Twisted).

**Node Guests** are arbitrary programs spawned and monitored by **Crossbar**.io, usually to run user defined application components. E.g. a Node Guest might be a program written in C++ using [**Autobahn**|Cpp](https://github.com/tavendo/AutobahnCpp), and connecting to the Node's application router via Unix domain sockets.

## Configuration File Format

The local configuration of a **Crossbar**.io node is defined in a **JSON file `.crossbar/config.json`** within the node directory.

A configuration defines a list of **Node Processes**

```javascript
{
   "processes": [
   ...
   ]
}
```

Only *Worker-* and *Guest Processes* are listed in the configuration. Each  *Worker Process* defines a list of *Modules* it runs:

```javascript
{
   "processes": [
      {
         "type": "worker",
         "modules": [
            {
               // a first module in the first worker
            },
            {
               // a second module in the first worker
            }
         ]
      },
      {
         "type": "worker",
         "modules": [
            {
               // a first module in the second worker
            }
         ]
      }   
   ]
}
```

Each **Node Process** must have a `type` defined, may contain `options` and usually will have `type` specific attributes. E.g. here is part of a **Worker Process** configuration

```javascript
{
   "processes": [
      {
         "type": "worker",
         "modules": [
            {
               "type": "router",
               "options": {
                  "pythonpath": [".."],
                  "cpu_affinity": [3]
               },
               "realms": {...},
               "transports": [...],
               "links": [...]
            }
         ]
      }
   ]
}
```

The following *Module Types* are defined:

1. **`"router"`**, see [[Router Configuration|Router Configuration]]
2. **`"container"`**, see [[Python Component Configuration]]
3. **`"connector.postgres"`** *(planned)*
4. **`"connector.oracle"`** *(planned)*
5. **`"connector.rest"`** *(planned)*
6. **`"connector.srdp"`** *(planned)*
