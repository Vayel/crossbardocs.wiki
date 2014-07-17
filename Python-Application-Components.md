[**Crossbar**.io](http://crossbar.io/) allows to integrate application components running on [Python](http://python.org/) into a WAMP based system.

Application components use [**Autobahn**](Python](https://github.com/tavendo/AutobahnPython) to connect to **Crossbar**.io.

The following is a step-by-step guide that shows how to run Python-based application components in a **Crossbar**.io connected system.

## Demo Application Component

Throughout this guide, we will explore the different options for running the following application component with **Crossbar**.io.

The **TimeService** component provides a procedure `com.timeservice.now` which takes no parameters and returns the current time.:

```python
import datetime
from twisted.internet.defer import inlineCallbacks
from autobahn.twisted.wamp import ApplicationSession


class TimeService(ApplicationSession):

   def __init__(self, realm):
      ApplicationSession.__init__(self)
      self._realm = realm

   def onConnect(self):
      self.join(self._realm)

   @inlineCallbacks
   def onJoin(self, details):

      def utcnow():
         print("I am being called;)")
         now = datetime.datetime.utcnow()
         return now.strftime("%Y-%m-%dT%H:%M:%SZ")

      try:
         reg = yield self.register(utcnow, 'com.timeservice.now')
         print("Ok, registered procedure for WAMP RPC ({})".format(reg.id))
      except Exception as e:
         print("Failed to register procedure: {}".format(e))
```

You can test the application component from the JavaScript frontends:

  * [Timeservice Frontend](https://github.com/tavendo/AutobahnPython/blob/master/examples/twisted/wamp/basic/rpc/timeservice/frontend.html)

Lots of more demo application components can be found [here](https://github.com/tavendo/AutobahnPython/tree/master/examples/twisted/wamp/basic).

## Prepare

Prepare a new project directory

```
mkdir ~/test1
cd test1
crossbar init
```

and save the above Python component into a file `~/test1/timeservice.py`.

For each experiment below, paste the contents for the listed **Crossbar**.io configuration into the file `~/test1/.crossbar/config.json` and start the node

```
cd ~/test1
crossbar start
```

## Router with Application Session

To start a router with an embedded application session that runs the application component, start a **Crossbar**.io node with the following configuration:

```javascript
{
   "processes": [
      {
         "type": "router",
         "options": {
            "pythonpath": [".."]
         },
         "realms": {
            "realm1": {
               "permissions": {
                  "anonymous": {
                     "create": true,
                     "join": true,
                     "access": {
                        "*": {
                           "publish": true,
                           "subscribe": true,
                           "call": true,
                           "register": true
                        }
                     }
                  }
               },
               "classes": [
                  "timeservice.TimeService"
               ]
            }
         },
         "transports": [
            {
               "type": "web",
               "endpoint": {
                  "type": "tcp",
                  "port": 8080
               },
               "paths": {
                  "/": {
                     "type": "static",
                     "directory": ".."
                  },
                  "ws": {
                     "type": "websocket",
                     "url": "ws://localhost:8080/ws"
                  }
               }
            }
         ]
      }
   ]
}
```

This will run a WAMP router for frontends to connect, and run an embedded WAMP session with the application component directly connected to the router.

Here is log output

```console
$ crossbar start
2014-03-25 16:54:59+0100 [Controller 11104] Log opened.
2014-03-25 16:54:59+0100 [Controller 11104] ============================== Crossbar.io ==============================

2014-03-25 16:54:59+0100 [Controller 11104] Crossbar.io 0.9.2 node starting
2014-03-25 16:55:00+0100 [Controller 11104] Warning, could not set process title (setproctitle not installed)
2014-03-25 16:55:00+0100 [Controller 11104] WampWebSocketServerFactory starting on 9000
2014-03-25 16:55:00+0100 [Controller 11104] Starting factory <autobahn.twisted.websocket.WampWebSocketServerFactory instance at 0x02F48260>
2014-03-25 16:55:00+0100 [Controller 11104] Worker PID 3956 process connected
2014-03-25 16:55:01+0100 [Worker 3956] Log opened.
2014-03-25 16:55:01+0100 [Worker 3956] Warning, could not set process title (setproctitle not installed)
2014-03-25 16:55:01+0100 [Worker 3956] Starting from node directory c:\Temp\test3\.crossbar.
2014-03-25 16:55:02+0100 [Worker 3956] Running on IOCPReactor reactor.
2014-03-25 16:55:02+0100 [Worker 3956] Entering event loop ..
2014-03-25 16:55:02+0100 [Worker 3956] Connected to node router.
2014-03-25 16:55:02+0100 [Controller 11104] Worker 3956: Started.
2014-03-25 16:55:02+0100 [Worker 3956] Worker procedures registered.
2014-03-25 16:55:02+0100 [Controller 11104] Worker 3956: PYTHONPATH extended.
2014-03-25 16:55:02+0100 [Worker 3956] Worker ready published (6257926285537248)
2014-03-25 16:55:02+0100 [Controller 11104] Worker 3956: CPU affinity is [0, 1, 2, 3]
2014-03-25 16:55:03+0100 [Controller 11104] Worker 3956: Router started (101)
2014-03-25 16:55:03+0100 [Controller 11104] Worker 3956: Realm started on router 101 (None)
2014-03-25 16:55:03+0100 [Controller 11104] Worker 3956: Class 'timeservice.TimeService' (1) started in realm 'realm1' on router 101
2014-03-25 16:55:03+0100 [Worker 3956] Ok, registered procedure for WAMP RPC (8930558121656713)
2014-03-25 16:55:03+0100 [Controller 11104] Worker 3956: Transport web/tcp (1) started on router 101
2014-03-25 16:55:03+0100 [Worker 3956] Site starting on 8080
2014-03-25 16:55:03+0100 [Worker 3956] Starting factory <twisted.web.server.Site instance at 0x039123A0>
2014-03-25 16:55:13+0100 [Worker 3956] I am being called
2014-03-25 16:55:15+0100 [Worker 3956] I am being called
2014-03-25 16:55:17+0100 [Worker 3956] I am being called
...
```


## Router and Application Process

To start a router together with a separate worker process that hosts the application components, start a **Crossbar**.io node with the following configuration:

```javascript
{
   "processes": [
      {
         "type": "router",
         "realms": {
            "realm1": {
               "permissions": {
                  "anonymous": {
                     "create": true,
                     "join": true,
                     "access": {
                        "*": {
                           "publish": true,
                           "subscribe": true,
                           "call": true,
                           "register": true
                        }
                     }
                  }
               }
            }
         },
         "transports": [
            {
               "type": "web",
               "endpoint": {
                  "type": "tcp",
                  "port": 8080
               },
               "paths": {
                  "/": {
                     "type": "static",
                     "directory": ".."
                  },
                  "ws": {
                     "type": "websocket",
                     "url": "ws://localhost:8080/ws"
                  }
               }
            }
         ]
      },
      {
         "type": "component.python",
         "options": {
            "pythonpath": [".."]
         },
         "class": "timeservice.TimeService",
         "router": {
            "type": "websocket",
            "endpoint": {
               "type": "tcp",
               "host": "localhost",
               "port": 8080
            },
            "url": "ws://localhost:8080/ws",
            "realm": "realm1"
         }
      }   
   ]
}
```

The application component will run in a separate process that connects over loopback TCP to the WAMP router.

Here is log output:

```console
$ crossbar start
2014-03-25 17:00:58+0100 [Controller 8316] Log opened.
2014-03-25 17:00:58+0100 [Controller 8316] ============================== Crossbar.io ==============================

2014-03-25 17:00:58+0100 [Controller 8316] Crossbar.io 0.9.2 node starting
2014-03-25 17:01:00+0100 [Controller 8316] Warning, could not set process title (setproctitle not installed)
2014-03-25 17:01:00+0100 [Controller 8316] WampWebSocketServerFactory starting on 9000
2014-03-25 17:01:00+0100 [Controller 8316] Starting factory <autobahn.twisted.websocket.WampWebSocketServerFactory instance at 0x02F88210>
2014-03-25 17:01:00+0100 [Controller 8316] Worker PID 11868 process connected
2014-03-25 17:01:00+0100 [Worker 11868] Log opened.
2014-03-25 17:01:00+0100 [Worker 11868] Warning, could not set process title (setproctitle not installed)
2014-03-25 17:01:00+0100 [Worker 11868] Starting from node directory c:\Temp\test3\.crossbar.
2014-03-25 17:01:02+0100 [Worker 11868] Running on IOCPReactor reactor.
2014-03-25 17:01:02+0100 [Worker 11868] Entering event loop ..
2014-03-25 17:01:02+0100 [Worker 11868] Connected to node router.
2014-03-25 17:01:02+0100 [Controller 8316] Worker 11868: Started.
2014-03-25 17:01:02+0100 [Worker 11868] Worker procedures registered.
2014-03-25 17:01:02+0100 [Controller 8316] Worker 11868: CPU affinity is [0, 1, 2, 3]
2014-03-25 17:01:02+0100 [Worker 11868] Worker ready published (6368298371809969)
2014-03-25 17:01:02+0100 [Controller 8316] Worker 11868: Router started (101)
2014-03-25 17:01:02+0100 [Controller 8316] Worker 11868: Realm started on router 101 (None)
2014-03-25 17:01:02+0100 [Controller 8316] Worker 11868: Transport web/tcp (1) started on router 101
2014-03-25 17:01:02+0100 [Controller 8316] Worker PID 1396 process connected
2014-03-25 17:01:02+0100 [Worker 11868] Site starting on 8080
2014-03-25 17:01:02+0100 [Worker 11868] Starting factory <twisted.web.server.Site instance at 0x039BC0A8>
2014-03-25 17:01:03+0100 [Worker 1396] Log opened.
2014-03-25 17:01:03+0100 [Worker 1396] Warning, could not set process title (setproctitle not installed)
2014-03-25 17:01:03+0100 [Worker 1396] Starting from node directory c:\Temp\test3\.crossbar.
2014-03-25 17:01:04+0100 [Worker 1396] Running on IOCPReactor reactor.
2014-03-25 17:01:04+0100 [Worker 1396] Entering event loop ..
2014-03-25 17:01:04+0100 [Worker 1396] Connected to node router.
2014-03-25 17:01:04+0100 [Controller 8316] Worker 1396: Started.
2014-03-25 17:01:04+0100 [Worker 1396] Worker procedures registered.
2014-03-25 17:01:04+0100 [Controller 8316] Worker 1396: PYTHONPATH extended.
2014-03-25 17:01:04+0100 [Worker 1396] Worker ready published (8827950169654184)
2014-03-25 17:01:04+0100 [Controller 8316] Worker 1396: CPU affinity is [0, 1, 2, 3]
2014-03-25 17:01:04+0100 [Controller 8316] Worker 1396: Component container started ().
2014-03-25 17:01:04+0100 [Controller 8316] Worker 1396: Class 'timeservice.TimeService' started in realm 'realm1'
2014-03-25 17:01:04+0100 [Worker 1396] Starting factory <autobahn.twisted.websocket.WampWebSocketClientFactory instance at 0x0371A058>
2014-03-25 17:01:04+0100 [Worker 1396] Ok, registered procedure for WAMP RPC (6070253069351296)
2014-03-25 17:01:24+0100 [Worker 1396] I am being called
2014-03-25 17:01:25+0100 [Worker 1396] I am being called
2014-03-25 17:01:27+0100 [Worker 1396] I am being called
...
```

## Router and Application Nodes

Lets start a **Crossbar**.io node with a router that listens on a TCP transport:

```javascript
{
   "processes": [
      {
         "type": "router",
         "realms": {
            "realm1": {
               "permissions": {
                  "anonymous": {
                     "create": true,
                     "join": true,
                     "access": {
                        "*": {
                           "publish": true,
                           "subscribe": true,
                           "call": true,
                           "register": true
                        }
                     }
                  }
               }
            }
         },
         "transports": [
            {
               "type": "web",
               "endpoint": {
                  "type": "tcp",
                  "port": 8080
               },
               "paths": {
                  "/": {
                     "type": "static",
                     "directory": ".."
                  },
                  "ws": {
                     "type": "websocket",
                     "url": "ws://localhost:8080/ws"
                  }
               }
            }
         ]
      }
   ]
}
```

Starting a second **Crossbar**.io node which will host an application component:

```javascript
{
   "processes": [
      {
         "type": "component.python",
         "options": {
            "pythonpath": [".."]
         },
         "class": "timeservice.TimeService",
         "router": {
            "type": "websocket",
            "endpoint": {
               "type": "tcp",
               "host": "localhost",
               "port": 8080
            },
            "url": "ws://localhost:8080/ws",
            "realm": "realm1"
         }
      }   
   ]
}
```

This node will run a single application host process with our application component. The process will connect over TCP loopback to our first node running the router.

> Notes:
> * Running application components in multiple processes will allow to make use of multi-core hardware.
> * The configuration of the application component could be easily changed to using e.g. Unix domain socket to connect to the router.

Here is log output from the first node (the router):

```console
$ crossbar start
2014-03-25 17:09:08+0100 [Controller 5468] Log opened.
2014-03-25 17:09:08+0100 [Controller 5468] ============================== Crossbar.io ==============================

2014-03-25 17:09:08+0100 [Controller 5468] Crossbar.io 0.9.2 node starting
2014-03-25 17:09:10+0100 [Controller 5468] Warning, could not set process title (setproctitle not installed)
2014-03-25 17:09:10+0100 [Controller 5468] Worker PID 1536 process connected
2014-03-25 17:09:10+0100 [Worker 1536] Log opened.
2014-03-25 17:09:10+0100 [Worker 1536] Warning, could not set process title (setproctitle not installed)
2014-03-25 17:09:10+0100 [Worker 1536] Starting from node directory c:\Temp\test3\.crossbar.
2014-03-25 17:09:12+0100 [Worker 1536] Running on IOCPReactor reactor.
2014-03-25 17:09:12+0100 [Worker 1536] Entering event loop ..
2014-03-25 17:09:12+0100 [Worker 1536] Connected to node router.
2014-03-25 17:09:12+0100 [Controller 5468] Worker 1536: Started.
2014-03-25 17:09:12+0100 [Worker 1536] Worker procedures registered.
2014-03-25 17:09:12+0100 [Controller 5468] Worker 1536: CPU affinity is [0, 1, 2, 3]
2014-03-25 17:09:12+0100 [Worker 1536] Worker ready published (2567887790300937)
2014-03-25 17:09:12+0100 [Controller 5468] Worker 1536: Router started (101)
2014-03-25 17:09:12+0100 [Controller 5468] Worker 1536: Realm started on router 101 (None)
2014-03-25 17:09:12+0100 [Controller 5468] Worker 1536: Transport web/tcp (1) started on router 101
2014-03-25 17:09:12+0100 [Worker 1536] Site starting on 8080
2014-03-25 17:09:12+0100 [Worker 1536] Starting factory <twisted.web.server.Site instance at 0x03A0C0A8>
...
```

And here is log output from the second node (Python component host):

```console
$ crossbar start
2014-03-25 17:09:23+0100 [Controller 8176] Log opened.
2014-03-25 17:09:23+0100 [Controller 8176] ============================== Crossbar.io ==============================

2014-03-25 17:09:23+0100 [Controller 8176] Crossbar.io 0.9.2 node starting
2014-03-25 17:09:24+0100 [Controller 8176] Warning, could not set process title (setproctitle not installed)
2014-03-25 17:09:24+0100 [Controller 8176] Worker PID 9332 process connected
2014-03-25 17:09:25+0100 [Worker 9332] Log opened.
2014-03-25 17:09:25+0100 [Worker 9332] Warning, could not set process title (setproctitle not installed)
2014-03-25 17:09:25+0100 [Worker 9332] Starting from node directory c:\Temp\test4\.crossbar.
2014-03-25 17:09:26+0100 [Worker 9332] Running on IOCPReactor reactor.
2014-03-25 17:09:26+0100 [Worker 9332] Entering event loop ..
2014-03-25 17:09:26+0100 [Worker 9332] Connected to node router.
2014-03-25 17:09:26+0100 [Controller 8176] Worker 9332: Started.
2014-03-25 17:09:26+0100 [Worker 9332] Worker procedures registered.
2014-03-25 17:09:26+0100 [Controller 8176] Worker 9332: PYTHONPATH extended.
2014-03-25 17:09:26+0100 [Worker 9332] Worker ready published (6941199339040298)
2014-03-25 17:09:26+0100 [Controller 8176] Worker 9332: CPU affinity is [0, 1, 2, 3]
2014-03-25 17:09:26+0100 [Worker 9332] Starting factory <autobahn.twisted.websocket.WampWebSocketClientFactory instance at 0x0372A058>
2014-03-25 17:09:26+0100 [Controller 8176] Worker 9332: Component container started ().
2014-03-25 17:09:26+0100 [Controller 8176] Worker 9332: Class 'timeservice.TimeService' started in realm 'realm1'
2014-03-25 17:09:26+0100 [Worker 9332] Ok, registered procedure for WAMP RPC (7714386604670815)
2014-03-25 17:09:38+0100 [Worker 9332] I am being called
2014-03-25 17:09:42+0100 [Worker 9332] I am being called
2014-03-25 17:09:43+0100 [Worker 9332] I am being called
...
```

## More examples

Lots of more demo application components can be found [here](https://github.com/tavendo/AutobahnPython/tree/master/examples/twisted/wamp/basic).
