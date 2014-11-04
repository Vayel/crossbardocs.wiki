Crossbar.io supports authenticating WAMP sessions using different mechanisms. One of those is [WAMP-Challenge-Response-Authentication](https://github.com/tavendo/WAMP/blob/master/spec/advanced.md#wamp-challenge-response-authentication), or WAMP-CRA in short.

WAMP Challenge-Response ("WAMP-CRA") authentication is a simple, secure authentication mechanism using a shared secret. The client and the server share a secret. The secret never travels the wire, hence WAMP-CRA can be used via non-TLS connections. The actual pre-sharing of the secret is outside the scope of the authentication mechanism.

Further, Crossbar.io allows two ways of providing the credentials for authentication:

1. static credential checking
2. dynamic credential checking

With *static credential checking*, you configure users and secrets in the Crossbar.io node configuration.

With *dynamic credential checking*, you specify the URI of a regular WAMP procedure in the Crossbar.io node configuration. The procedure will then be called to actually check a user.

## Static Credential Checking

To configure WAMP-CRA using static credentials, here is part of a Crossbar.io node configuration:

```json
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
                  "ws": {
                     "type": "websocket",
                     "auth": {
                        "wampcra": {
                           "type": "static",
                           "users": {
                              "joe": {
                                 "secret": "secret2",
                                 "role": "frontend"
                              },
                              "peter": {
                                 "secret": "prq7+YkJ1/KlW1X0YczMHw==",
                                 "role": "frontend",
                                 "salt": "salt123",
                                 "iterations": 100,
                                 "keylen": 16
                              }
                           }
                        }
                     }
                  }
               }
            }
         ]
...
   ]
}
```
