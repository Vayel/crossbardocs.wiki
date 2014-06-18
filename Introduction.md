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

* [[Crossbar.io Architecture|Architecture]]
* [Why WAMP?](http://wamp.ws/why/)
