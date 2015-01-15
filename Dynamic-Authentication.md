## Introduction

In addition to the specific authentication methods which Crossbar.io implements, it has support for dynamic authentication. With this, you can write your own authentication method which gets called by Crossbar.io whenever a client first attempts authentication via a transport/path with dynamic authentication set.

There are currently the following examples for this:

* [WAMP-CRA dynamic](https://github.com/crossbario/crossbarexamples/tree/master/authenticate/wampcradynamic)
* [Ticket dynamic](https://github.com/crossbario/crossbarexamples/tree/master/authenticate/ticketdynamic/python)

