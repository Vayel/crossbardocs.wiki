With **Crossbar**.io, *authentication* and *authorization* of WAMP connections are orthogonal aspects which can be configured on transports and routers running on a node.

*WAMP authentication* is described [[Authentication|Authentication]]. This chapter is about *WAMP authorization* concepts and configuration.


A *Client* connects to a *Router* establishing a WAMP session by joining a *Realm*. The *Client* can announce which authentication methods it is willing to perform to authenticate itself. The *Router* will choose an authentication method and initiate the authentication procedure.

When the authentication succeeds, the *Router* will have determined (at least) an authentication role (`authrole`) for the *Client*. The `authrole` is the role under which the *Client* was authenticated for the *Realm* joined.

The *Permissions* a *Client* gets is then determined by the *Realm-Role* combination.

E.g. a client that joined realm `realm1` with role `role1` might have a set of permissions:

1. Allow to **call** any procedure
2. Disallow to **register** procedures
3. Allow to **subscribe** to any topic
4. Allow to **publish** to any topic that starts with URI `com.example.frontend`

```javascript
"realms": [
   {
      "name": "realm1",
      "roles": [
         {
            "name": "role1",
            "permissions": [
               {
                  "uri": "*",
                  "publish": false,
                  "subscribe": true,
                  "call": true,
                  "register": false
               },
               {
                  "uri": "com.example.frontend.*",
                  "publish": true,
                  "subscribe": true,
                  "call": true,
                  "register": false
               }
            ]
         }
      ]
   }
]
```
