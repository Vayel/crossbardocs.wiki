Write me.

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

```python
import datetime
from autobahn.twisted.wamp import ApplicationSession


class TimeService(ApplicationSession):

   def onConnect(self):
      self.join("realm1")

   def onJoin(self, details):

      def utcnow():
         now = datetime.datetime.utcnow()
         return now.strftime("%Y-%m-%dT%H:%M:%SZ")

      self.register(utcnow, 'com.timeservice.now')
```