SSL/TLS Interception Proxies sit between browsers and Web/WebSocket servers, unwrapping a secure TLS connection to look inside the payload of the traffic. Here is an [introduction](http://www.secureworks.com/cyber-threat-intelligence/threats/transitive-trust/).

## Products

### Barracuda Web Filter

According to an Barracuda sales engineer (2014/07/08), the [Barracuda Web Filter](https://www.barracuda.com/products/webfilter) does **NOT** support WebSocket. Hence, WAMP-over-WebSocket will not work.

It is unclear whether the appliance allows to exclude (via configuration) certain target URLs from interception, and if doing so would make WebSocket work on such configured target addresses.

It is unclear whether WAMP-over-HTTP/longpoll would work for that appliance.
