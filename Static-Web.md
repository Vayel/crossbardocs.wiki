**Crossbar**.io includes a full-featured WAMP router to wire up your application components.

But if you serve HTML5 Web clients from **Crossbar**.io, the **static web assets** for your frontends like HTML, JavaScript and image files needs to be hosted somewhere as well.

You can host static content on your existing Web server or a static hosting service like Amazon S3. It does not matter if your **Crossbar**.io nodes reside on different domain names like the static content.

However, you can also let **Crossbar**.io also host the static assets. This possible by using a **Web transport** with your router.

Here is an example configuration

```javascript
{
   "processes": [
      {
         "type": "router",
         "realms": {
            ...
         },
         "transports": [
            {
               "type": "web",
               "endpoint": "tcp:8080",
               "directory": "..",
               "options": {
                  ...
               },
               "paths": {
                  ...
               }
            }
         ]
      }
   ]
}
```

The Web transport has a couple of parameters:

 * `type` must be `"web"` (required)
 * `endpoint` is the endpoint to listen on (required)
 * `directory` is the base directory to serve from. Can be an absolute path or a path relative to the **Crossbar**.io node directory. (required)
 * `options` is an optional dictionary for additional configuration options (see below)
 * `paths` is an optional dictionary for configuring subpaths (see below)

The available options are:

 * `enable_directory_listing`: set to `true` to enable rendering of directory listings.

Now, you likely will want to serve not only static assets, but WAMP as well. The Web transport allows to configure individual paths with different services, including a WebSocket transport:

```javascript
{
   "type": "web",
   "endpoint": "tcp:8080",
   "directory": "..",
   "paths": {
      "ws": {
         "type": "websocket",
         "url": "ws://localhost:8080"
      }
   }
}
```

This will make the subpath **/ws** into a WebSocket transport. All other paths (other than **/ws**) will still serve static assets (from the base directory configured).

The WebSocket transport as used in above (as a subpath service) has all the parameters and options like the standalone WebSocket transport. The only exception is **endpoint**, which must be provided with standalone WebSocket transport, but which is ignored when running as a subpath service (since the endpoint is already configured on the base Web transport).

## Path Services

**Crossbar**.io implements multiple subpath services for use with Web transports:

 1. WebSocket (`type == "websocket"`)
 2. Static (`type == "static"`)
 3. JSON (`type == "json"`)
 4. CGI (`type == "cgi"`)
 5. Long-Poll (`type == "longpoll"`)

```javascript
"paths": {
   "ws": {
      "type": "websocket",
      "url": "ws://localhost:8080",
      "options": {
         "enable_webstatus": true
      },
      "cookie": {},
      "auth": {
         "mozilla_persona": {
            "mapped_role": "com.myapp.user"
         }
      }                 
   },
   "fallback": {
      "type": "longpoll",
      "timeout": 2000
   },
   "downloads": {
      "type": "static",
      "directory": "build"
   },
   "cgi": {
      "type": "cgi",
      "directory": "./cgi_scripts"
   },
   "config": {
      "type": "json",
      "value": {
         "param1": "foobar",
         "param2": [1, 2, 3]
      }
   }
}
```
