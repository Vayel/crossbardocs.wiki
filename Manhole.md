A useful feature for developers working on the Crossbar.io code base (not application developers) is **Manhole**:

Manhole allows you to log into live running Crossbar.io **Worker** processes via SSH. You can then inspect and modify the internals *while running*.

> Note that Manhole applies to **Worker** processe (routers and component containers). It is not available for **Guest** processes or the node **Controller** process.

Here is how you configure a Worker for accepting Manhole SSH connections:

```javascript
{
   "processes": [
      {
         "type": "worker",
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
         "modules": [
            ...
         ]
      }
   ]
}
```

**Manhole** requires 2 parameters:

* `endpoint`
* `users`

The `endpoint` parameter defines where Manhole will listen for incoming SSH connection. You can use any options for `endpoint`, for example setup a Unix domain socket endpoint, or restrict listening to an interface (e.g. loopback).

The `users` parameter defines authorized users and their passwords.

> Caution: Obviously, storing passwords in configuration files is unsafe! A user logged into your live server can do **anything**. This feature is for development - not production. You have been warned.
