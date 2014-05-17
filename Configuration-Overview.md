There are three types of processes running within a **Crossbar**.io node:

 1. *Controller* (exactly one)
 2. *Worker* (zero or more)
 3. *Guest* (zero or more)

The *Controller* is the main process managing, controlling and monitoring a single **Crossbar**.io node. At any point, there is exactly one node *Controller* process running for a given node directory (if the node is started).

*Workers* are processes spawned by **Crossbar**.io to isolate functionality and scale up performance on multi-core systems. *Workers* can run WAMP routers and WAMP component containers hosting application components written in Python (using [**Autobahn**|Python](https://github.com/tavendo/AutobahnPython)/Twisted).

*Guests* are arbitrary programs spawned and monitored by **Crossbar**.io, usually to run user defined application components written in languages other than Python. E.g. a *Guest* might be a program written in C++ using [**Autobahn**|Cpp](https://github.com/tavendo/AutobahnCpp) or JavaScript using [**Autobahn**|JS](https://github.com/tavendo/AutobahnJS), connecting back to a WAMP router running inside a *Worker*.

## Configuration File Format

The local configuration of a **Crossbar**.io node is defined in a **JSON file `.crossbar/config.json`** within the node directory.

> The default path `CBDIR/config.json` of the configuration file can be overridden using the `--cbdir` and `--config` options of the **Crossbar**.io command line interface (CLI). See `crossbar start --help`.

A configuration defines a list of **Node Processes**

```javascript
{
   "processes": [
   ...
   ]
}
```

Only *Worker* and *Guest* processes are listed in the configuration (not the node *Controller*).

## Workers

Each  *Worker* defines a list of *Modules* it runs:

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

Each *Worker* must have a `type == "worker"` set, may contain `options` and must have `modules` defined, e.g.

```javascript
{
   "processes": [
      {
         "type": "worker",
         "options": {
            ...
         },
         "modules": [
            {
               "type": "router",
               "realms": {...},
               "transports": [...],
               "links": [...]
            }
         ]
      }
   ]
}
```

The following *Module* types are currently defined:

1. **`"router"`**, see [[Router Configuration|Router Configuration]]
2. **`"container"`**, see [[Python Component Configuration]]
3. **`"connector.postgres"`** *(planned)*
4. **`"connector.oracle"`** *(planned)*
5. **`"connector.rest"`** *(planned)*
6. **`"connector.srdp"`** *(planned)*
