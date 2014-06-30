This chapter is about WAMP **authorization** concepts and configuration with Crossbar.io. WAMP **authentication** is described in [[Authentication|Authentication]].

> Note: This feature is not yet implemented in Crossbar.io - planned for Q3/2014.

# Introduction

*Authentication* with Crossbar.io determines the identity of a connecting WAMP *Client*, while *authorization* determines which permissions a *Client* is granted, once it's identity has been established.

With **Crossbar**.io, *authentication* and *authorization* of WAMP connections are orthogonal aspects which can be configured on transports and routers running on a node.

Permissions in the context of WAMP refers to allowance of the four main interactions

* call
* register
* publish
* subscribe

E.g. is a client allowed to call procedure `com.example.proc1` or is a client allowed to subscribe topic `com.example.topic1`?

The natural place to *enforce* authorization is the WAMP router. The router is the one actually doing the WAMP call and event routing, and it is hence the right place to put restrictions regarding routing into effect. 

# Authorization Procedure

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
