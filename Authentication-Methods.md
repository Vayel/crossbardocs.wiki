Crossbar.io supports authentication via:

 1. Mozilla Persona
 2. Client TLS Certificates
 3. WAMP Challenge-Response

## Mozilla Persona

Crossbar.io can authenticate WAMP/WebSocket connections in a fully WebSocket based authentication procedure using Cookies and Mozilla Persona.

All web pages using authenticated WAMP/WebSocket connections can be hosted fully statically. No dynamic Web endpoint is involved. Also, no client side local storage apart from a cookie is utilized.

To enable Mozilla Persona based authentication on a router and a realm:

```javascript
   "processes": [
      {
         "type": "router",
         "realms": {
            "realm1": {
               "roles": {
                  "com.myapp.user": {
                     "authentication": {
                        "mozilla-persona": {}
                     },
                     "grants": {
                        "create": true,
                        "join": true,
                        "access": {
                           "*": {
                              "publish": true,
                              "subscribe": true,
                              "call": true,
                              "register": true
                           }
                        }
                     }
                  }
               }
            }
         }
```