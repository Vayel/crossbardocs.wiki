There are two main types of processes running within a **Crossbar**.io node:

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

## Local Configuration

The local configuration of a **Crossbar**.io node is defined in a **[JSON](http://www.json.org/) file `.crossbar/config.json`** within the node directory.

> The default path of the configuration file can be overridden using the `--cbdir` and `--config` options of the **Crossbar**.io command line interface (CLI). See `crossbar start --help`.

A configuration has two sections for `controller` configuration and definition of `workers`

```javascript
{
   "controller": {
   },
   "workers": [
   ]
}
```

> Only *Worker* and *Guest* processes are listed in the configuration (not the node *Controller*).

You can check a configuration by doing:

```shell
oberstet@corei7ub1310:~/mynode1$ crossbar check
Checking local configuration file /home/oberstet/mynode1/.crossbar/config.json
Checking process item 1 ..
Checking process item 2 ..
Checking process item 3 ..
Checking module item 1 ..
Checking realm item 1 ('realm1') ..
Checking transport item 1 ..
Ok, configuration file looks good.
```

> `crossbar check` will do quite some checks to see if there are any syntactical issues, e.g. invalid attributes. It will NOT catch all possible configuration issues. E.g. if you configure 2 router transports listening on the *same* TCP port, that won't work. In this case, you will only get error feedback upon starting the node.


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

The following *Module* types are currently implemented:

1. **`router`**, see [[Router Configuration|Router Configuration]]
2. **`container`**, see [[Container Configuration]]

The following *Module* types are on our roadmap (planning):

3. **`connector.postgres`**
4. **`connector.oracle`**
5. **`connector.rest`**
6. **`connector.srdp`**
