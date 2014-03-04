> Caution: **Crossbar**.io is currently under major refactoring, migrating to [WAMP v2](https://github.com/tavendo/WAMP/tree/master/spec). Functionality is only partially migrated (e.g. database connectors are still missing), and **Crossbar**.io is currently only tested on Linux.
> 

## Installation

**For installation on Windows, please the [[here|Installation on Windows]].**

As a prerequisite, you will need to have [Python 2](http://python.org/) and [pip](http://www.pip-installer.org/en/latest/installing.html) installed.

Then, to install **Crossbar**.io:

	pip install crossbar

This will install the `crossbar` command. To get help on **Crossbar**.io, type:

	crossbar --help

To upgrade **Crossbar**.io from a previous version:

	pip install --upgrade crossbar

## Initializing a node

**Crossbar**.io runs from a node directory, which you can initialize

        cd ~
        mkdir test1
        cd test1
	crossbar init

This will create a `.crossbar` directory which holds **Crossbar**.io node information, including a node configuration file `.crossbar/config.json` (see below).

## Starting a node

To start your **Crossbar**.io node:

        cd ~/test1
	crossbar start

**Crossbar**.io will log starting of the node:

```
$ crossbar start
2014-03-04 15:23:05+0100 [-] Log opened.
2014-03-04 15:23:05+0100 [-] Crossbar.io 0.9.0-5 node starting
2014-03-04 15:23:06+0100 [-] Worker forked with PID 4868
2014-03-04 15:23:07+0100 [-] Worker 4868: Router started
2014-03-04 15:23:07+0100 [-] Worker 4868: Class 'crossbar.demo.TimeService' (1) started in realm 'realm1'
2014-03-04 15:23:07+0100 [-] Worker 4868: Class 'crossbar.demo.TickService' (2) started in realm 'realm1'
2014-03-04 15:23:07+0100 [-] Worker 4868: Transport web/tcp:8080 (1) started
...
```

## Testing

The demo configuration of **Crossbar**.io will automatically start two demo application components, which you can test from the JavaScript frontends:

  * [Timeservice Frontend](https://github.com/tavendo/AutobahnPython/blob/master/examples/twisted/wamp/basic/rpc/timeservice/frontend.html)
  * [Ticker Frontend](https://github.com/tavendo/AutobahnPython/blob/master/examples/twisted/wamp/basic/pubsub/basic/frontend.html)

The demo configuration file `.crossbar/config.json` created starts a WAMP router with two transports (TCP + Unix domain sockets).

It will also start the `crossbar.demo.TimeService` application component embedded in the router, and start the `crossbar.demo.TickService` application component in a separate worker, connected to the router via Unix domain sockets.

## More Examples

You can run any of the application components from [here](https://github.com/tavendo/AutobahnPython/tree/master/examples/twisted/wamp/basic).

If the application component isn't installed as a Python package, you need to provide a class path:

     "options": {
        "classpaths": [".", "/home/oberstet/scm/tavendo/autobahn/AutobahnPython/examples/twisted/wamp/basic"]
     },

and then the respective application components
	
	"classes": [
		"rpc.progress.backend.Component",
		"rpc.pubsub.backend.Component"
	]

