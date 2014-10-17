Old Web browsers like IE8 and IE9 do no support WebSocket natively. *One* option to work around is using [web-socket-js](https://github.com/gimite/web-socket-js), a WebSocket implementation written in Adobe Flash.

When using Adobe Flash to open a TCP socket, Flash will only allow the (outgoing) TCP connection *after* checking for a so called *Flash policy file* on the target server. And this policy file needs to be served on TCP port 843.

Crossbar.io includes a *pseudo transport* for serving a Flash policy file. It is a *pseudo* transport, since in itself, it does not provide a WAMP transport, but it's only purpose is to serve the Flash policy.

You can try this via an application template included:

```console
$ cd ~/mynode1
$ crossbar init --template flash
$crossbar start
```

When you look at the node configuration generated (`.crossbar/config.json`), you'll find:

```json
{
   "workers": [
      {
         "type": "router",
         ...
         "transports": [
            ...
            {
               "type": "flashpolicy",
               "allowed_domain": "*",
               "allowed_ports": [8080],
               "endpoint": {
                  "type": "tcp",
                  "port": 843
               }
            }
         ]
      }
   ]
}
```
