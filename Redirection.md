Here is how you would redirect HTTP (and WebSocket) on port 80 to secure HTTPS on port 443:

```javascript
{
   "type": "web",
   "endpoint": "tcp:80",
   "paths": {
      "/": {
         "type": "redirect",
         "url": "https://tavendo.com"
      }
   }
}
```

> This assumes the host's name is **tavendo.com**

You can also redirect subpaths:

```javascript
{
   "type": "web",
   "endpoint": "tcp:8080",
   "paths": {
      "/": {
         "type": "static",
         "directory": "../../example"
      },
      "ws": {
         "type": "websocket",
         "url": "ws://localhost:8080/ws"
      },
      "tavendo": {
         "type": "redirect",
         "url": "http://tavendo.com"
      }
   }
}
```

