The default transport for WAMP is WebSocket. For clients not supporting WebSocket, the WAMP specification defines a transport that runs over a HTTP long-poll mechanism.

## Configuration

The *Long-Poll Service* is configured on a path of a Web transport - here is part of a Crossbar configuration:

```javascript
{   
   "workers": [
      {
         "type": "router",
         ...
         "transports": [
            {
               "type": "web",
               ...
               "paths": {
                  ...
                  "lp": {
                     "type": "longpoll"
                  }
               }
            }
         ]
      }
   ]
}
```

The service dictionary has the following parameters:

option | description
---|---
**`type`** | MUST be `"longpoll"` (*required*)
**`options`** | A dictionary of options (optional, see below).

The `options` dictionary has the following configuration parameters:

option | description
---|---
**`request_timeout`** | An integer which determines the timeout in seconds of long-poll requests. If 0, do not timeout. (default: **10**)
**`session_timeout`** | An integer which determines the timeout on inactivity of sessions. If 0, do not timeout. (default: **30**)
**`queue_limit_bytes`** | Limit the number of total queued bytes. If 0, don't enforce a limit. (default: **131072**)
**`queue_limit_messages`** | Limit the number of queued messages. If 0, don't enforce a limit. (default: **100**)
**`debug`** | A boolean that activates debug output for this service. (default: **false**).
