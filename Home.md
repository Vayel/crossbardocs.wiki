Welcome to the [**Crossbar**.io](http://crossbar.io) documentation.

**Crossbar**.io is an *application router* that allows to build distributed systems out of application components which are loosely coupled.

Application components talk to each other over WAMP - a communication protocol that provides two powerful messaging patterns: calling remote procedures ("Remote Procedure Calls") and publishing events ("Publish & Subscribe").

Essentially, what **Crossbar**.io provides is the *routing* of calls and events between application components. In a robust, secure and scalable way.

Application components can be written in multiple languages, e.g. Python, JavaScript, Java or C++. Not only that, but each application component can run under it's *native* run-time system. E.g. a JavaScript backend component can run under NodeJS, while a Python component can run under CPython or PyPy.


## General

* How Crossbar.io [[compares with|Comparison]] and [[relates to|Project Relations]] other projects
* [[Contributors welcome|Contributing]]!!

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


## Getting Started

**Crossbar**.io runs on **Linux**, **\*BSD**, **OSX** and **Windows** under [CPython 2.7](https://www.python.org/) and [PyPy 2](http://pypy.org/).

> Note: **Crossbar**.io is prepared to run on Python 3.3+, and is expected to do so when [Twisted support for Python 3](http://twistedmatrix.com/trac/wiki/Plan/Python3) includes all features used.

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

