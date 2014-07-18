**Crossbar**.io is a open source **unified application router** which enables application developers to create powerful systems from loosely coupled application components.

Application components can talk freely to each other, whether running locally or when distributed over different machines using the application messaging services provided by **Crossbar**.io. They communicate using [**WAMP (Web Application Messaging Protocol)**](http://wamp.ws), an open protocol which provides easy to use *remote procedure calls* and *real-time event notifications*.

WAMP libraries exist for multiple languages (currently: [JavaScript](http://autobahn.ws/js) [(2)](https://github.com/KSDaemon/wampy.js), [Python](http://autobahn.ws/python), [C++](https://github.com/tavendo/AutobahnCpp), [PHP](https://github.com/voryx/Thruway), [Objective-C](https://github.com/mogui/MDWamp), [Erlang](https://github.com/bwegh/erwa)), so that application components can be implemented in a language which best fits the purpose.

This enables application architectures such as

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_integration.png)

([[more application scenarios|Application Scenarios]])

**Crossbar**.io is high-performant, scalable, robust and secure, and distributed as Open Source under the AGPL v3 license.

It is written on top of [AutobahnPython](https://github.com/tavendo/AutobahnPython) and [Twisted](http://twistedmatrix.com) and runs on **Linux**, **\*BSD**, **OSX** and **Windows** under [CPython 2.7](https://www.python.org/) and [PyPy 2](http://pypy.org/).

> **Crossbar**.io runs on Twisted (not asyncio - but see below) and is prepared to work with Python 3.3+ as soon as [Twisted support for Python 3](http://twistedmatrix.com/trac/wiki/Plan/Python3) includes all features used.

*Where to go*

* [[Quick start to installing Crossbar.io and running a template sample app|Quick Start]]
* [[Learn more about application scenarios|Application Scenarios]]
* [[Overview of language-specific guides to getting started|Choose your Weapon]]
* [Try out some demos](https://demo.crossbar.io/)