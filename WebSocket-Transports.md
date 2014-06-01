Here is an example for a WAMP-over-WebSocket *Transport*:

```javascript
{
   "type": "websocket",
   "endpoint": {
      "type": "tcp",
      "port": 8080
   }
}
```


The available parameters for WebSocket transports are:

parameter | description
---|---
**`id`** | The (optional) transport ID - this must be unique within the router this transport runs in (default: **"transportN"** where N is numbered starting with 1)
**`endpoint`** | Please see [[Endpoints|Endpoints]] (**required**)
**`url`** | The WebSocket server URL to use (default: **None**)
**`serializers`** | List of WAMP serializers to announce/speak, must be from `json` and `msgpack` (default: **all available**)
**`options`** | Please see [[WebSocket Options|WebSocket Options]]
