A useful feature for developers working on the Crossbar.io code base (not application developers) is **Manhole**:

Manhole allows you to log into **live** running Crossbar.io *Controller* or *Native Worker* processes via SSH. You can then inspect and modify the internals while running.

> Note that Manhole applies to *Controller* and *Native Worker* (*Routers* and *Containers*). It is not available for **Guest Worker** processes.

Here is how you configure a *Worker* for accepting Manhole SSH connections:

```javascript
{
   "controller": {
   },
   "workers": [
      {
         "type": "router",
         "manhole": {
            "endpoint": {
               "type": "tcp",
               "port": 6022
            },
            "users": [
               {
                  "user": "oberstet",
                  "password": "secret"
               }
            ]
         },
         "transports": [
            {
               "type": "websocket",
               "endpoint": {
                  "type": "tcp",
                  "port": 8080
               }
            }
         ]
      }
   ]
}
```

**Manhole** requires 2 parameters:

* `endpoint`
* `users`

The `endpoint` parameter defines where Manhole will listen for incoming SSH connection. You can use any options for `endpoint`, for example setup a Unix domain socket endpoint, or restrict listening to an interface, e.g. loopback:

```javascript
"endpoint": {
   "type": "tcp",
   "port": 6022,
   "interface": "127.0.0.1"
}
```

The `users` parameter defines authorized users and their passwords.

> Caution: Obviously, storing passwords in configuration files is unsafe! A user logged into your live server can do **anything**. This feature is for development - not production. You have been warned.

Given above config, you can then log into the Worker via SSH:

```shell
ssh -p 6022 oberstet@127.0.0.1
``` 

which will drop you into an interactive, colored Python shell:

```python
>>> dir()
['__builtins__', 'worker']
>>> worker
<__main__.WorkerProcess instance at 0x27e6b48>
>>> worker.uptime()
3066.588492
>>> 
```

The `worker` is an instance of `crossbar.worker.process.WorkerProcess` (see [here](https://github.com/crossbario/crossbar/blob/master/crossbar/crossbar/worker/process.py)).

This object is connected to the local Crossbar.io node controller process and is the entry point into everything happening inside the Worker.