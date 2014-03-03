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


