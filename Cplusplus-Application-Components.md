## Example Configuration

The following is a complete **Crossbar**.io configuration that starts
* a Web server
* a WAMP-WebSocket service
* 2 WAMP-RawSocket services (one over TCP, the other over Unix Domain Socket)
* an [C++ application component](https://github.com/tavendo/AutobahnCpp/blob/master/examples/register1_cb.cpp) connecting over Unix Domain Socket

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

Here is a log output

```console
2014-04-08 17:53:01+0200 [Controller  28549] Crossbar.io 0.9.3 node starting
2014-04-08 17:53:01+0200 [Controller  28549] Loading from local config '/home/oberstet/scm/tavendo/crossbar/crossbar/crossbar/.crossbar/config.json' ..
2014-04-08 17:53:01+0200 [Controller  28549] Worker PID 28550 process connected
2014-04-08 17:53:01+0200 [Worker 1    28550] Log opened.
2014-04-08 17:53:01+0200 [Worker 1    28550] Starting from node directory /home/oberstet/scm/tavendo/crossbar/crossbar/crossbar/.crossbar.
2014-04-08 17:53:02+0200 [Worker 1    28550] Running on EPollReactor reactor.
2014-04-08 17:53:02+0200 [Worker 1    28550] Entering event loop ..
2014-04-08 17:53:02+0200 [Controller  28549] Worker 28550: Started.
2014-04-08 17:53:02+0200 [Controller  28549] Worker 28550: PYTHONPATH extended.
2014-04-08 17:53:02+0200 [Controller  28549] Worker 28550: CPU affinity is [0, 1, 2, 3, 4, 5, 6, 7]
2014-04-08 17:53:02+0200 [Controller  28549] Worker 28550: Router started (1)
2014-04-08 17:53:02+0200 [Controller  28549] Worker 28550: Realm started on router 1 (None)
2014-04-08 17:53:02+0200 [Worker 1    28550] Site starting on 8080
2014-04-08 17:53:02+0200 [Worker 1    28550] Starting factory <twisted.web.server.Site instance at 0x3fdf518>
2014-04-08 17:53:02+0200 [Controller  28549] Worker 28550: Transport web/tcp (1) started on router 1
2014-04-08 17:53:02+0200 [Worker 1    28550] CrossbarWampRawSocketServerFactory starting on 8090
2014-04-08 17:53:02+0200 [Worker 1    28550] Starting factory <crossbar.router.protocol.CrossbarWampRawSocketServerFactory instance at 0x4036560>
2014-04-08 17:53:02+0200 [Controller  28549] Worker 28550: Transport rawsocket/tcp (2) started on router 1
2014-04-08 17:53:02+0200 [Worker 1    28550] CrossbarWampRawSocketServerFactory starting on u'/tmp/router1'
2014-04-08 17:53:02+0200 [Worker 1    28550] Starting factory <crossbar.router.protocol.CrossbarWampRawSocketServerFactory instance at 0x4036a28>
2014-04-08 17:53:02+0200 [Controller  28549] Worker 28550: Transport rawsocket/unix (3) started on router 1
2014-04-08 17:53:02+0200 [Controller  28549] Guest 28551: Program started.
2014-04-08 17:53:02+0200 [Controller  28549] Guest 28551: Started.
2014-04-08 17:53:02+0200 [Controller  28549] Local configuration loaded.
2014-04-08 17:53:02+0200 [Controller  28549] WampWebSocketServerFactory starting on 9000
2014-04-08 17:53:02+0200 [Controller  28549] Starting factory <autobahn.twisted.websocket.WampWebSocketServerFactory instance at 0x2de1b90>
2014-04-08 17:53:02+0200 [Guest 1     28551] Read 35 bytes from stdin
2014-04-08 17:53:02+0200 [Guest 1     28551] Running on Boost version 105600
2014-04-08 17:53:02+0200 [Guest 1     28551] Connected to WAMP router.
2014-04-08 17:53:02+0200 [Guest 1     28551] Starting ASIO I/O loop ..
2014-04-08 17:53:02+0200 [Guest 1     28551] Session joined to realm with session ID 6588452471687941
2014-04-08 17:53:02+0200 [Guest 1     28551] Registered with registration ID 8931958075095954
2014-04-08 17:53:13+0200 [Guest 1     28551] Someone is calling add2() ..
2014-04-08 17:53:14+0200 [Guest 1     28551] Someone is calling add2() ..
2014-04-08 17:53:14+0200 [Guest 1     28551] Someone is calling add2() ..
...
```

