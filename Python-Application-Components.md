[**Crossbar**.io](http://crossbar.io/) allows to integrate application components running on [Python](http://python.org/) into a WAMP based system.

Application components use [**Autobahn**|Python](https://github.com/tavendo/AutobahnPython) to connect to **Crossbar**.io.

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
               "endpoint": "tcp:8080",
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
            "classpaths": ["."]
         },
         "class": "timeservice.TimeService",
         "router": {
            "type": "websocket",
            "endpoint": "tcp:localhost:8080",
            "url": "ws://localhost:8080/ws",
            "realm": "realm1"
         }
      }
  ]
}
```

The application component will run in a separate process that connects over loopback TCP to the WAMP router.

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
               "endpoint": "tcp:8080",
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
            "classpaths": ["."]
         },
         "class": "timeservice.TimeService",
         "router": {
            "type": "websocket",
            "endpoint": "tcp:localhost:8080",
            "url": "ws://localhost:8080/ws",
            "realm": "realm1"
         }
      }
   ]
}
```

This node will run a single application host process with our application component. The process will connect over Unix domain sockets to our first node running the router.

Running application components in multiple processes will allow to make use of multi-core hardware.

The configuration of the application component could be easily changed to using TCP to connect to the router. That would work for local TCP loopback, but also remotely from a different host.


## More examples

Lots of more demo application components can be found [here](https://github.com/tavendo/AutobahnPython/tree/master/examples/twisted/wamp/basic).
