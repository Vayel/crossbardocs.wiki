With Crossbar.io, *authentication* and *authorization* of WAMP connections are orthogonal aspects which can be configured on transports and routers running on a node.

WAMP *authorization* is described [here](Authorization). This chapter is about *WAMP authentication* concepts and configuration.

## Introduction

Crossbar.io supports authentication via:

 1. **Mozilla Persona**
 2. **Client TLS Certificates** *(under develeopment)*
 3. **WAMP Challenge-Response** *(under develeopment)*
 4. **One-time-token based** *(under develeopment)*

During (successful) authentication, Crossbar.io will determine an **authid** for the client connecting.
The **authid** is then mapped to an **authrole**, and the **realm** together with the **authrole** will determine the permissions the client will have.

In case of Mozilla Persona, the **authid** will be the email address of the authenticated user.
In case of client TLS certificates, the **authid** will be the Common Name ("CN") of the certificate, most likely the fully qualified domain name of the host connecting.

## Mozilla Persona

To quote Mozilla:
> [Persona](http://www.mozilla.org/en-US/persona/) allows you to sign in to sites using any of your existing email addresses; and if you use Yahoo! or Gmail for email, you will be able to sign in without having to create a new password.

And **Crossbar**.io can authenticate WAMP/WebSocket connections in a fully WebSocket based authentication procedure using Cookies and [Mozilla Persona](http://www.mozilla.org/en-US/persona/).

All web pages using authenticated WAMP/WebSocket connections can be hosted fully statically. No dynamic Web endpoint is involved. Also, no client side local storage apart from a cookie is utilized.

**To enable Mozilla Persona based authentication on a WebSocket transport:**

```javascript
{
   "type": "websocket",
   "endpoint": {
      "type": "tcp",
      "port": 8080
   },
   "url": "ws://localhost:8080/ws",
   "cookie": {},
   "auth": {
      "mozilla_persona": {
         "role": {
            "type": "static",
            "value": "com.myapp.user"
         }
      }
   }
}
```

This will enable both Cookie tracking and Mozilla Persona.

> Note: You can activate Mozilla Persona without Cookie tracking. But user will then need to login each and every time via Mozilla Persona, since no Cookie is set to track the authentication.

The above configuration maps any connection which is succesfully authenticated via Mozilla Persona to the **authrole** `com.myapp.user`. The mapped role can then be used on a **realm** to specify permissions the connection will have:

```javascript
"realms": {
   "realm1": {
      "permissions": {
         "com.myapp.user": {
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
```

The Mozilla Persona configuration has a couple of options:

```javascript
"mozilla_persona": {
   "audience": "http://localhost:8080",
   "provider": "https://verifier.login.persona.org/verify"
}
```

* `audience` is the audience value given to the Persona ID service when verifying authentications. When no value is configured, this is set from the WebSocket `origin` from the WebSocket opening handshake.
* `provider` is the URL of the Persona ID service to be used. When no value is configured, this is set to the Mozilla Persona ID service

The Cookie tracking also has some options:

```javascript
"cookie": {
   "name": "crossbar",
   "length": 16,
   "max_age": 86400
}
```

* `name` is the field name where Crossbar.io will store it's (random) tracking ID within the Cookie set. The default is `"cbtid"`.
* `length` is the length of the value for the tracking ID. The default is 24 (which amounts to 144 bits of randomness). The default should be large enough to reduce the collision probability to essentially zero.
* `max_age` is the maximum Cookie lifetime in seconds. The default is (approximately) 1 year.

To use Persona based authentication in Autobahn](JS, set a challenge handler that processes Mozilla Persona challenges:

```javascript
function onchallenge (session, method, extra) {
   if (method === "mozilla-persona") {
      return autobahn.auth_persona(session, currentUser);
   } else {
      console.log("don't know how to authentication using " + method);
   }
}

var connection = new autobahn.Connection({
   url: 'ws://localhost:8080/ws',
   realm: 'realm1',
   onchallenge: onchallenge
});
```
You can find a complete example [here](https://github.com/crossbario/crossbar/tree/master/example/persona).