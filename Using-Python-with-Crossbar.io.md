Throughout this guide, we will explore the different options for running the following application component with Crossbar.io.

```python
import datetime
from autobahn.twisted.wamp import ApplicationSession

class TimeService(ApplicationSession):

   def __init__(self, realm):
      ApplicationSession.__init__(self)
      self._realm = realm

   def onConnect(self):
      self.join(self._realm)

   def onJoin(self, details):
      def utcnow():
         now = datetime.datetime.utcnow()
         return now.strftime("%Y-%m-%dT%H:%M:%SZ")

      self.register(utcnow, 'com.timeservice.now')
```

## Router and Application Nodes

Lets start a Crossbar.io node with a router that listens on two transports, TCP and Unix domain sockets:

```javascript
{
   "processes": [
      {
         "type": "router",
         "realms": {
            "realm1": {
               "roles": {
                  "com.example.anonymous": {
                     "authentication": null,
                     "grants": {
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
            }
         },
         "transports": [
            {
               "type": "websocket",
               "endpoint": "tcp:9000",
               "url": "ws://localhost:9000"
            },
            {
               "type": "websocket",
               "endpoint": "unix:/tmp/mysocket",
               "url": "ws://localhost"
            }
         ]
      }
   ]
}
```

Starting a second Crossbar.io node which will host an application component:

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
            "endpoint": "unix:/tmp/mysocket",
            "url": "ws://localhost",
            "realm": "realm1"
         }
      }
   ]
}
```

This node will run a single application host process with our application component. The process will connect over Unix domain sockets to our first node running the router.

## Router and Application Process

```javascript
{
   "processes": [
      {
         "type": "router",
         "realms": {
            "realm1": {
               "roles": {
                  "com.example.anonymous": {
                     "authentication": null,
                     "grants": {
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
            }
         },
         "transports": [
            {
               "type": "websocket",
               "endpoint": "tcp:9000",
               "url": "ws://localhost:9000"
            },
            {
               "type": "websocket",
               "endpoint": "unix:/tmp/mysocket",
               "url": "ws://localhost"
            }
         ]
      },
      {
         "type": "component.python",
         "options": {
            "classpaths": ["/home/oberstet/tmp"]
         },
         "class": "timeservice.TimeService",
         "router": {
            "type": "websocket",
            "endpoint": "unix:/tmp/mysocket",
            "url": "ws://localhost",
            "realm": "realm1"
         }
      }
   ]
}
```


## Router with Application Session

```javascript
{
   "processes": [
      {
         "type": "router",
         "options": {
            "classpaths": ["/home/oberstet/tmp"]
         },
         "realms": {
            "realm1": {
               "roles": {
                  "com.example.anonymous": {
                     "authentication": null,
                     "grants": {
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
               },
               "classes": [
                  "timeservice.TimeService"
               ]
            }
         },
         "transports": [
            {
               "type": "websocket",
               "endpoint": "tcp:9000",
               "url": "ws://localhost:9000"
            }
         ]
      }
   ]
}
```
