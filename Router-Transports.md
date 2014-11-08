[WAMP](http://wamp.ws/) runs over any transport with the following characteristics (see the [spec](https://github.com/tavendo/WAMP/blob/master/spec/basic.md#transports)):

1. message-based
2. reliable
3. ordered
4. bidirectional (full-duplex)

Over which WAMP transport an application component is connected to a router does not matter. It's completely transparent from the application component point of view.

## Crossbar.io Transport Support

Crossbar.io currently supports **18** WAMP transports in total:

![Crossbar.io: supported WAMP Transports](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_transports_1.png)

References:

 * [WAMP-WebSocket Transport](https://github.com/tavendo/WAMP/blob/master/spec/basic.md#websocket-transport)
 * [WAMP-HTTP/Longpoll Transport](https://github.com/tavendo/WAMP/blob/master/spec/advanced.md#long-poll-transport)
 * [WAMP-RawSocket Transport](https://github.com/tavendo/WAMP/issues/77)

## Common WAMP Transports

The most common transports are the following:

![Common WAMP Transports](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_transports_2.png)

## Configuration

For configuring *Transports* with *Routers*, please see

* [WebSocket Transports](WebSocket Transports)
* [RawSocket Transports](RawSocket Transports)
* [Web Transports and Services](Web Transports and Services)

