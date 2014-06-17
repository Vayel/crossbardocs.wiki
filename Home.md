Welcome to the [**Crossbar**.io](http://crossbar.io) documentation.

**Crossbar**.io is a [WAMP](http://wamp.ws) application router written on top of [AutobahnPython](https://github.com/tavendo/AutobahnPython) and [Twisted](http://twistedmatrix.com) that runs on **Linux**, **\*BSD**, **OSX** and **Windows** under [CPython 2.7](https://www.python.org/) and [PyPy 2](http://pypy.org/).

> **Crossbar**.io runs on Twisted (not asyncio - but see below) and is prepared to work with Python 3.3+ as soon as [Twisted support for Python 3](http://twistedmatrix.com/trac/wiki/Plan/Python3) includes all features used.

**Crossbar**.io can **host application components** created

* using [AutobahnPython](https://github.com/tavendo/AutobahnPython) with (**) Python 2.7/3.3+ on [Twisted](http://twistedmatrix.com) / [asyncio](https://docs.python.org/3/library/asyncio.html) (see [here](http://autobahn.ws/python/#python-support))
* using [AutobahnJS](https://github.com/tavendo/AutobahnJS) with JavaScript and [NodeJS](http://nodejs.org/)
* using [AutobahnC++](https://github.com/tavendo/AutobahnCpp) with C++ 11 and [Boost/ASIO](http://www.boost.org/)

and generally **any program that can talk WAMP** over TCP loopback or Unix domain sockets.

> **: **Crossbar**.io can run components using a 2nd, parallel Python installation under any variant desired. The Python under which **Crossbar**.io *itself* runs needs to be Python 2.7 / Twisted nevertheless.

<!--
More:

* How Crossbar.io [[compares with|Comparison]] and [[relates to|Project Relations]] other projects
* [[Contributors welcome|Contributing]]!!
-->

## Quick Start

**Step 1: Install Crossbar.io**

Get [Python](http://python.org) and install **Crossbar**.io with required dependencies

```shell
pip install crossbar
```
> To install *all optional parts* as well, do `pip install crossbar[tls,msgpack,manhole,system]`

**Step 2: Create an App**

Create a **Hello world!** application with a **HTML5/JavaScript frontend** and **Python backend**:

```shell
crossbar init --template hello:python --appdir hello
```
**OR**

Create a **Hello world!** application with a **HTML5/JavaScript frontend** and **NodeJS backend**:

```shell
crossbar init --template hello:nodejs --appdir hello
```

> You will need to install AutobahnJS for Node by doing `npm install -g autobahn` and have `NODE_PATH` set so Node finds it.

**Step 3: Run the App**

Start the **Crossbar**.io node

```shell
cd hello
crossbar start
```

and open [`http://localhost:8080/`](http://localhost:8080/) in your browser.

## Background

* [[Crossbar.io Architecture|Architecture]]
* [Why WAMP?](http://wamp.ws/why/)

## Getting Started

Get started by following the installation recipes

* [[Installation on Linux|Installation on Linux]]
* [[Installation on FreeBSD|Installation on FreeBSD]]
* [[Installation on Mac OS X|Installation on Mac OS X]]
* [[Installation on Windows|Installation on Windows]]
* [[Installation from Source|Installation from Source]]

move on to

* [[First Steps|First Steps]]

and then dive into

* [[Getting started with Python|Getting started with Python]]
* [[Getting started with NodeJS|Getting started with NodeJS]]
* [[Getting started with C++|Getting started with C++]]

## Programming

The following are language specific guides for application developers working with Crossbar.io.

* [[HTML5 Application Components|HTML5 Application Components]]
* [[Node.js Application Components|Node.js Application Components]]
* [[Python Application Components|Python Application Components]]
* [[Cplusplus Application Components|Cplusplus Application Components]]

## Configuration
* [[Configuration Overview|Configuration Overview]]
  - [[Endpoints|Endpoints]]
  - [[Native Worker Options|Native Worker Options]]
  - [[Process Enviroments|Process Environments]]
* [[Router Configuration|Router Configuration]]
  - Router Transports
     - [[WebSocket Transports|WebSocket Transports]]
     - [[RawSocket Transports|RawSocket Transports]]
     - [[Web Transports and Services|Web Transports and Services]]
        - [[Static Web Service|Static Web Service]]
        - [[Web Redirection Service|Web Redirection Service]]
        - [[JSON Value Service|JSON Value Service]]
        - [[CGI Script Service|CGI Script Service]]
        - [[WSGI Host Service|WSGI Host Service]]
        - [[WAMP Long-Poll Service|WAMP Long-Poll Service]]
        - [[HTTP Pusher Service|HTTP Pusher Service]]
  - [[Router Components|Router Components]]
  - [[Authentication|Authentication]]
  - [[Authorization|Authorization]]
* [[Container Configuration|Container Configuration]]
* [[Guest Configuration|Guest Configuration]]

## Going to Production
* [[Running on privileged ports|Running on privileged ports]]
* [[Secure WebSocket and HTTPS|Secure WebSocket and HTTPS]]
* [[WebSocket Options|WebSocket Options]]
* [[WebSocket Compression|WebSocket Compression]]
* [[Automatic startup and restart|Automatic startup and restart]]
* [[Network Tuning|Network Tuning]]
* [[Network Monitoring|Network Monitoring]]

## Compliance and Performance
* [[WebSocket Compliance Testing|WebSocket Compliance Testing]]
* [[Browser Support|Browser Support]]

## Hacking Crossbar.io

Notes for developers working on the **Crossbar**.io code base (*not* application developers).

* [[Manhole|Manhole]]
* [[Management API|Management API]]

## Contributing to the project

* [[Contributing to the project|Contributing to the project]]