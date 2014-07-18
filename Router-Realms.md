Crossbar.io uses *Realms* to as domains to allow separations of routing and administration.

A WAMP session between Crossbar.io and a *Client* is always attached to a single *Realm*.

This means e.g. that with

* Client 1 connected to "realmOne"
* Client 2 connected to "realmOne"
* Client 3 connected to "realmTwo"

on the same Crossbar.io router, and both Client 2 and Client 3 subscribed to topic "com.example.mytopic", when Client 1 publishes an event to "com.example.mytopic", only Client 2, which is connected to the same realm as Client 1, will receive this event.

The realm for the session is selected as part of session establishment, e.g. for a connection and session using [Autobahn|JS](http://autobahn.ws/js),

```
var connection = new autobahn.Connection({
         url: 'ws://127.0.0.1:9000/',
         realm: 'realm1'
      });
```

*Read more:*

[[Router Configuration]]



