[Heroku](https://www.heroku.com/) is a Platform-as-a-Service cloud vendor that allows to run applications in so-called *Dynos*, which are like glorified [OS containers](http://en.wikipedia.org/wiki/Operating_system%E2%80%93level_virtualization).

Crossbar.io can be run on Heroku. Here we describe what you need to do.

## Setup your application

* https://devcenter.heroku.com/articles/websockets
* https://devcenter.heroku.com/articles/python-pip

## Crossbar.io configuration

Crossbar.io can create a complete node configuration and "Hello, world". Here is how you would create a Python based "Hello, world" application:

```
crossbar init --template hello:python
```

The configuration generated will make Crossbar.io listen on the *fixed* port 8080 for incoming Web and WebSocket connections.

However, Heroku does not allow to expose *fixed* ports from Dynos to the outside world, but routes HTTP (and WebSocket) request coming in from the Internet via a Heroku frontend load-balancer to Dynos - to a **dynamically assigned port**. Read more [here](https://devcenter.heroku.com/articles/http-routing).

When a Dyno starts, the Dyno will get assigned an externally visible port, and inside the Dyno, the environment variable `PORT` will allow you to access the assigned port number.

Because of this, we need to modify the Crossbar.io node configuration:

1. In the Web transport, insted of `8080`, we configure the value `"$PORT"`. This will make Crossbar.io read the value dynamically upon startup from the environment variable.
2. Since the main transport is now listening on a dynamic port, we start a second (WebSocket) transport on our router on fixed port `9000` for the container worker to connect to

Here is a complete, working configuration:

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

## What you get

When you Heroku app is started, you should be able to access the generated "Hello, world" Crossbar.io demo application like

![Crossbar.io on Heroku 2](https://raw.githubusercontent.com/wiki/crossbario/crossbar/images/heroku2.png)

Crossbar.io renders a status page when you visit the WebSocket endpoint from a browser:

![Crossbar.io on Heroku 1](https://raw.githubusercontent.com/wiki/crossbario/crossbar/images/heroku1.png)

As you can see in above, the IP and port that Crossbar.io runs on is an *internal* IP - behind the Heroku load-balancer, on a private network (`10.x.x.x`).

When looking at the WebSocket network connection from the browser dev tools, you can again see from the headers sent in the initial WebSocket opening handshake that a proxy is in place:

![Crossbar.io on Heroku 3](https://raw.githubusercontent.com/wiki/crossbario/crossbar/images/heroku3.png)
