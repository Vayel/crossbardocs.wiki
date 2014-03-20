**Crossbar**.io includes a full-featured WAMP router to wire up your application components. However, if you serve HTML5 Web clients from **Crossbar**.io, the **static web assets** for your frontends like HTML, JavaScript and image files needs to be hosted somewhere as well.

You can host static content on your existing (external) Web server or a static hosting service like Amazon S3. It does not matter if your **Crossbar**.io nodes reside on domain names different from the static content.

However, you can also let **Crossbar**.io host the static assets. This is useful and convenient, since you don't need an external Web server just to serve your static content. **Crossbar**.io can act as a Web server for that content as well.

## Configuration

The **Static Web Service** is configured on a subpath of a **Web Transport** and allows to expose static Web content.

The Web content served can come from two sources:

* directories on the filesystem
* resources within Python packages

## Serving from Directories

Here is an example configuration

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

The available options are:

 * `enable_directory_listing`: set to `true` to enable rendering of directory listings.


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

The Static subpath service can serve static assets from a directory. This directory can be different from the base directory of the containing Web transport.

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
   "download": {
      "type": "static",
      "directory": "/var/download"
   }
}
```

Here, the **Web Transport** has it's base path `/` configured to be `static` and pointing to directory `..` relative to the node directory. Whereas the *subpath* `download` is configured to be of type `static` and pointing to the directory `/var/download`.