> Caution: **Crossbar**.io is currently under major refactoring, migrating to [WAMP v2](https://github.com/tavendo/WAMP/tree/master/spec). Functionality is only partially migrated (e.g. database connectors are still missing), and **Crossbar**.io is currently only tested on Linux.
> 

## Installation

**For installation on Windows, please the [[here|Installation on Windows]].**

As a prerequisite, you will need to have [Python 2](http://python.org/) and [pip](http://www.pip-installer.org/en/latest/installing.html) installed.

The, to install **Crossbar**.io:

	pip install crossbar

This will install the `crossbar` command. To get help on **Crossbar**.io, type:

	crossbar --help

To upgrade **Crossbar**.io from a previous version:

	pip install --upgrade crossbar

## Initializing a node

**Crossbar**.io runs from a node data directory, which you can initialize

	crossbar init --cbdata ./test1

This will create a `test1` data directory, together with a configuration file `test1/config.json` (see below).

## Starting a node

To start your **Crossbar**.io node:

	crossbar start --cbdata ./test1

**Crossbar**.io will log starting of the node:

	oberstet@corei7ub1310:~/tmp$ crossbar start --cbdata ./test1
	2014-02-25 18:45:46+0100 [-] Log opened.
	2014-02-25 18:45:46+0100 [-] Worker forked with PID 9053
	2014-02-25 18:45:46+0100 [-] Worker forked with PID 9054
	2014-02-25 18:45:46+0100 [-] Log opened.
	2014-02-25 18:45:46+0100 [-] Log opened.
	2014-02-25 18:45:47+0100 [-] Worker 9053: starting on EPollReactor ..
	2014-02-25 18:45:47+0100 [-] Worker 9054: starting on EPollReactor ..
	2014-02-25 18:45:47+0100 [-] Worker 9053: Router started.
	2014-02-25 18:45:47+0100 [-] Worker 9053: Class 'crossbar.demo.TimeService' (1) started in realm 'realm1'
	2014-02-25 18:45:47+0100 [-] WampWebSocketServerFactory starting on 9000
	2014-02-25 18:45:47+0100 [-] Starting factory <autobahn.twisted.websocket.WampWebSocketServerFactory instance at 0x3036d88>
	2014-02-25 18:45:47+0100 [-] Worker 9053: Transport websocket/tcp:9000 (1) started
	2014-02-25 18:45:47+0100 [-] WampWebSocketServerFactory starting on '/tmp/mysocket'
	2014-02-25 18:45:47+0100 [-] Starting factory <autobahn.twisted.websocket.WampWebSocketServerFactory instance at 0x3037908>
	2014-02-25 18:45:47+0100 [-] Worker 9053: Transport websocket/unix:/tmp/mysocket (2) started
	2014-02-25 18:45:47+0100 [-] Starting factory <autobahn.twisted.websocket.WampWebSocketClientFactory instance at 0x3485bd8>
	2014-02-25 18:45:47+0100 [-] Worker 9054: Component container started.
	2014-02-25 18:45:47+0100 [-] Worker 9054: Class 'crossbar.demo.TickService' started in realm 'realm1'
	...

## Testing

The demo configuration of **Crossbar**.io will automatically start two demo application components, which you can test from the JavaScript frontends:

  * [Timeservice Frontend](https://github.com/tavendo/AutobahnPython/blob/master/examples/twisted/wamp/basic/rpc/timeservice/frontend.html)
  * [Ticker Frontend](https://github.com/tavendo/AutobahnPython/blob/master/examples/twisted/wamp/basic/pubsub/basic/frontend.html)

The demo configuration file `test1/config.json` created starts a WAMP router with two transports (TCP + Unix domain sockets).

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

