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
               "endpoint": {
                  "type": "tcp",
                  "port": 8080
               },
               "options": {
                  ...
               },
               "paths": {
                  "/": {
                     "type": "static",
                     "directory": ".."
                  },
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
 * `paths` is a dictionary for configuring subpaths (see below). The path `"/"` MUST always be specified, and configured with `type` either `"static"` or `"redirect"`. The keys in `paths` MUST be proper (atomic) components from the HTTP URI scheme. Nestings subpaths is [currently](https://github.com/crossbario/crossbar/issues/10) not possible.
 * `options` is an optional dictionary for additional configuration options (see below).

The available **`options`** are:

option | description
---|---
**`access_log`** | set to `true` to enable Web access logging (default: **false**)
**`display_tracebacks`** | set to `true` to enable rendering of Python tracebacks (default: **false**)
**`hsts`** | set to `true` to enable HSTS (only applicable when using a TLS endpoint) (default: **false**)
**`hsts_max_age`** | for HSTS, use this maximum age (only applicable when using a TLS endpoint). (default: **31536000**)
**`hixie76_aware`** | set to `true` to support use of WebSocket Hixie-76 on any path services configured (default: **false**)
**`enable_directory_listing`** | set to `true` to enable rendering of directory listings. (default: **false**)

Now, you likely will want to serve not only static assets, but WAMP as well. The Web transport allows to configure individual paths with different services, including a WebSocket transport:

```javascript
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
}
```

This will make the subpath **/ws** into a WebSocket transport. All other paths (other than **/ws**) will serve static assets from the directory specified. The directory path can be absolute or relative to the `.crossbar` directory.

The WebSocket transport as used in above (as a subpath service) has all the parameters and options like the standalone WebSocket transport. The only exception is **endpoint**, which must be provided with standalone WebSocket transport, but which is ignored when running as a subpath service (since the endpoint is already configured on the base Web transport).

The URL in the WebSocket part of the configuration MUST include the path component. In above, since the WebSocket transport runs on the path **/ws**, the correct URL is **ws://localhost:8080/ws**. A standalone WebSocket transport's URL would have been **ws://localhost:8080**.

## Path Services

**Crossbar**.io implements multiple subpath services for use with Web transports:

 1. WebSocket
 2. Static
 3. JSON
 4. CGI
 5. Long-Poll

The WebSocket subpath service runs a WebSocket transport as part of a Web transport on a URL subpath.

The Static subpath service can serve static assets from a directory. This directory can be different from the base directory of the containing Web transport.

The JSON subpath service can expose part of the configuration file under a URL path and returning a document of JSON MIME type.

Here is an example that combines three services:

```javascript
"paths": {
   "/": {
      "type": "static",
      "directory": ".."
   },
   "ws": {
      "type": "websocket",
      "url": "ws://localhost:8080/ws",
   },
   "downloads": {
      "type": "static",
      "directory": "/home/someone/downloads"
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

The CGI service is described [[here|CGI Scripts]].

The long-poll service will allow to run WAMP over long-poll fallback.