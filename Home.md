Welcome to the [**Crossbar**.io](http://crossbar.io) documentation. Jump into the **[[Quick Start|Quick Start]]** or read more ..

## Introduction

**Crossbar**.io is a high-performance, robust and secure [WAMP](http://wamp.ws) application router written on top of [AutobahnPython](https://github.com/tavendo/AutobahnPython) and [Twisted](http://twistedmatrix.com) that runs on **Linux**, **\*BSD**, **OSX** and **Windows** under [CPython 2.7](https://www.python.org/) and [PyPy 2](http://pypy.org/).

> **Crossbar**.io runs on Twisted (not asyncio - but see below) and is prepared to work with Python 3.3+ as soon as [Twisted support for Python 3](http://twistedmatrix.com/trac/wiki/Plan/Python3) includes all features used.

**Crossbar**.io can **host application components** created using

* [AutobahnPython](https://github.com/tavendo/AutobahnPython) with (**) Python 2.7/3.3+ on [Twisted](http://twistedmatrix.com) / [asyncio](https://docs.python.org/3/library/asyncio.html) (see [here](http://autobahn.ws/python/#python-support))
* [AutobahnJS](https://github.com/tavendo/AutobahnJS) with JavaScript and [NodeJS](http://nodejs.org/)
* [AutobahnC++](https://github.com/tavendo/AutobahnCpp) with C++ 11 and [Boost/ASIO](http://www.boost.org/)
* and more like PHP and Erlang

and generally **any program that can talk WAMP** over TCP loopback or Unix domain sockets.

> \**: **Crossbar**.io can run components using a 2nd, parallel Python installation under any variant desired. The Python under which **Crossbar**.io *itself* runs needs to be Python 2.7 / Twisted nevertheless.

*Read more:*

* [x] - [ ] [[Application Scenarios|Application Scenarios]]
* [x] [[Crossbar.io Architecture|Architecture]]
* [x] [Why WAMP?](http://wamp.ws/why/)

## Getting Started

* [x] [[Quick Start|Quick Start]]
* [x] [[First Steps at the Command Line]]

### Choose your Weapon

* [x] [[Getting started with Python|Getting started with Python]]
* [x] [[Getting started with NodeJS|Getting started with NodeJS]]
* [ ] [[Getting started with C++|Getting started with Cplusplus]]
* [x] [[Getting started with Erlang|Getting started with Erlang]]
* [ ] [[Getting started with PHP|Getting started with PHP]]

### Installation

* [x] **[[Installation from Source|Installation from Source]]**
* [ ] [[Installation on Linux|Installation on Linux]]
* [ ] [[Installation on FreeBSD|Installation on FreeBSD]]
* [ ] [[Installation on Mac OS X|Installation on Mac OS X]]
* [ ] [[Installation on Windows|Installation on Windows]]

## Administration

### Configuration

* [ ] [[Configuration Overview|Configuration Overview]]
  - [ ] [[Endpoints|Endpoints]]
  - [ ] [[Native Worker Options|Native Worker Options]]
  - [ ] [[Process Enviroments|Process Environments]]
* [ ] [[Router Configuration|Router Configuration]]
  - [ ] [[Router Realms|Router Realms]]
  - [ ] [[Router Transports|Router Transports]]
     - [ ] [[WebSocket Transports|WebSocket Transports]]
     - [ ] [[RawSocket Transports|RawSocket Transports]]
     - [ ] [[Web Transports and Services|Web Transports and Services]]
        - [ ] [[Static Web Service|Static Web Service]]
        - [ ] [[Web Redirection Service|Web Redirection Service]]
        - [ ] [[JSON Value Service|JSON Value Service]]
        - [ ] [[CGI Script Service|CGI Script Service]]
        - [ ] [[WSGI Host Service|WSGI Host Service]]
        - [ ] [[WAMP Long-Poll Service|WAMP Long-Poll Service]]
        - [ ] [[HTTP Pusher Service|HTTP Pusher Service]]
  - [ ] [[Router Components|Router Components]]
  - [ ] [[Authentication|Authentication]]
  - [ ] [[Authorization|Authorization]]
* [ ] [[Container Configuration|Container Configuration]]
* [ ] [[Guest Configuration|Guest Configuration]]

### Going to Production

* [ ] [[Running on privileged ports|Running on privileged ports]]
* [ ] [[Secure WebSocket and HTTPS|Secure WebSocket and HTTPS]]
* [ ] [[WebSocket Options|WebSocket Options]]
* [ ] [[WebSocket Compression|WebSocket Compression]]
* [ ] [[Automatic startup and restart|Automatic startup and restart]]
* [ ] [[Network Tuning|Network Tuning]]
* [ ] [[Network Monitoring|Network Monitoring]]
* [ ] [[Reverse Proxies|Reverse Proxies]]
* [ ] [[SSL/TLS Interception Proxies]]

### Compliance and Performance

* [ ] [[WebSocket Compliance Testing|WebSocket Compliance Testing]]
* [ ] [[Browser Support|Browser Support]]

## Programming

The following are language specific guides for application developers working with Crossbar.io.

* Writing Application Components
  - [ ] [[HTML5 Application Components|HTML5 Application Components]]
  - [ ] [[Node.js Application Components|Node.js Application Components]]
  - [ ] [[Python Application Components|Python Application Components]]
  - [ ] [[Cplusplus Application Components|Cplusplus Application Components]]
* Advanced Topics
  - [ ] [[Database Programming with PostgreSQL]]
  - [ ] [[Session Metaevents|Session Metaevents]]

## Contributing

Notes for developers working on the **Crossbar**.io code base (*not* application developers).

* [ ] [[Contributing to the project|Contributing to the project]]
* [ ] [[Manhole|Manhole]]
* [ ] [[Management API|Management API]]
