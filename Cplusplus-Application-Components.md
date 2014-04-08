```javascript
{
   "processes": [
      {
         "type": "worker",
         "options": {
            "pythonpath": [".."]
         },
         "modules": [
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
                  },
                  {
                     "type": "rawsocket",
                     "endpoint": {
                        "type": "tcp",
                        "port": 8090
                     },
                     "serializer": "msgpack"
                  },
                  {
                     "type": "rawsocket",
                     "endpoint": {
                        "type": "unix",
                        "path": "/tmp/router1"
                     },
                     "serializer": "msgpack"
                  }
               ]
            }
         ]
      },
      {
         "type": "guest",
         "executable": "/home/oberstet/scm/tavendo/autobahn/AutobahnCpp/build/examples/register1_cb",
         "stdout": "close",
         "stderr": "log",
         "stdin": {
            "type": "json",
            "value": [1, "hello, world", {"foo": "bar"}],
            "close": true
         },
         "arguments": ["/tmp/router1"],
         "workdir": "/tmp"
      }
   ]
}
```