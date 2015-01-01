How to run Crossbar.io on Heroku ...


```json
{ 
    "controller": { 
    }, 
    "workers": [ 
       { 
          "type": "router", 
          "options": { 
             "pythonpath": [".."] 
          }, 
          "realms": [ 
             { 
                "name": "realm1", 
                "roles": [ 
                   { 
                      "name": "anonymous", 
                      "permissions": [ 
                         { 
                            "uri": "*", 
                            "publish": true, 
                            "subscribe": true, 
                            "call": true, 
                            "register": true 
                         } 
                      ] 
                   } 
                ] 
             } 
          ], 
          "transports": [ 
             { 
                "type": "websocket", 
                "endpoint": { 
                   "type": "tcp", 
                   "port": 9000 
                } 
             }, 
             { 
                "type": "web", 
                "endpoint": { 
                   "type": "tcp", 
                   "port": "$PORT" 
                }, 
                "paths": { 
                   "/": { 
                      "type": "static", 
                      "directory": "../hello/web" 
                   }, 
                   "ws": { 
                      "type": "websocket" 
                   } 
                } 
             } 
          ] 
       }, 
       { 
          "type": "container", 
          "options": { 
             "pythonpath": [".."] 
          }, 
           "components": [ 
             { 
                "type": "class", 
                "classname": "hello.hello.AppSession", 
                "realm": "realm1", 
                "transport": { 
                   "type": "websocket", 
                   "url": "ws://127.0.0.1:9000", 
                   "endpoint": { 
                      "type": "tcp", 
                      "host": "127.0.0.1", 
                      "port": 9000 
                  } 
                } 
             } 
          ] 
       } 
    ] 
} 
```

![Crossbar.io on Heroku 1](https://raw.githubusercontent.com/wiki/crossbario/crossbar/images/heroku1.png)
![Crossbar.io on Heroku 2](https://raw.githubusercontent.com/wiki/crossbario/crossbar/images/heroku2.png)
![Crossbar.io on Heroku 3](https://raw.githubusercontent.com/wiki/crossbario/crossbar/images/heroku3.png)
