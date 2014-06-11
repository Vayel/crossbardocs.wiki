## Introduction

Imagine you have an existing application which isn't based on WAMP components. Say a REST or classical Web application using HTTP.

Now what if you just want to *add* some real-time features *without* changing your existing app to use WAMP?

This is where the *HTTP Pusher Service* of Crossbar can help.

The *HTTP Pusher* is a service that can be configured on a path of a Crossbar Web transport. The service allows to submit PubSub events via plain old HTTP/POST requests. Crossbar will receive the event data, and forward the event via standard WAMP to any connected subscribers.

## Try it

Create a Crossbar sample configuration and code snippets:

```shell
mkdir $HOME/test1
cd $HOME/test1
crossbar init --template pusher
```

This will create the following files:

```shell
./.crossbar
./.crossbar/config.json
./publish.py
./publish_signed.py
./README.md
./web
./web/autobahn.min.js
./web/index.html
```

Now start Crossbar:

```shell
crossbar start
```

and open [http://localhost:8080](http://localhost:8080) in your browser. Open the JavaScript console to see events received.

To submit events via HTTP/POST, you can use [curl](http://curl.haxx.se/)

```shell
curl -H "Content-Type: application/json" \
   -d '{"topic": "com.myapp.topic1", "args": ["Hello, world"]}' \
   http://127.0.0.1:8080/push
```

or any other HTTP/POST capable tool or library. Blocking or non-blocking. Does not matter.

## Using Python

To make using the *HTTP Pusher* service even easier, we've created a (trivial) library which you can install by doing:

```shell
pip install crossbarconnect
```

You can publish events from Python by running

```shell
python publish.py
```

or for signed requests

```shell
python publish_signed.py
```

## Configuration

```javascript
{
   "controller": {
   },
   "workers": [
      {
         "type": "router",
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
               "type": "web",
               "endpoint": {
                  "type": "tcp",
                  "port": 8080
               },
               "paths": {
                  "/": {
                     "type": "static",
                     "directory": "../web"
                  },
                  "ws": {
                     "type": "websocket"
                  },
                  "push": {
                     "type": "pusher",
                     "realm": "realm1",
                     "role": "anonymous",
                     "options": {
                        "debug": true
                     }
                  },
                  "pushsigned": {
                     "type": "pusher",
                     "realm": "realm1",
                     "role": "anonymous",
                     "options": {
                        "key": "foobar",
                        "secret": "secret",
                        "post_body_limit": 8192,
                        "timestamp_delta_limit": 10,
                        "require_ip": ["192.168.1.1/255.255.255.0", "127.0.0.1"],
                        "require_tls": false
                     }
                  }
               }
            }
         ]
      }
   ]
}
```