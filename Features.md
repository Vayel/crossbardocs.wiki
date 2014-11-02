## WAMP Application Router

* realtime RPC and PubSub routing
* multiple realms per router (mutliple routing & authorization domains)
* Authentication via

  * WAMP-CRA (challenge-response mechanism)
  * Mozilla Persona
  * OTP (e.g for Google Authenticator)
  * cookie-based
  * TLS client certificate (planned)

* Authorization
  * static for URI + role + realm combinations
  * dynamic via custom authorizations handlers - use any callable WAMP procedure for authorization


## WAMP Advanced Profile Features

* Subscriber Black & Whitelisting
* Publisher and caller identification
* Meta-events:

  + session join & leave 


## Multi-Transport & Serialization

* Serializations: 

  * JSON
  * msgpack

* Framings:
  
  * WebSocket
  * RawSocket
  * HTTP/long poll

* Transport

  * TCP/TLS
  * Unix Domain Socket
  * Unix pipes 

## Polyglot Application Components

* Application components can be written in any language for which a WAMP library exists.
* Current WAMP libraries exist for:

  * Python
  * JavaScript
  * PHP
  * Java
  * C++
  * Objective-C
  * C#
  * Erlang

## Component Host

* host WAMP application components in Crossbar
* **Native Worker** - native hosting and deep control for Python components
* **Guest Worker** - start, stop and monitoring for components in any runtime (e.g. NodeJS, PHP, Java)

## Embedded Web Server

* static web server
* uses Twisted
* configurable paths

  * redirection
  * JSON value
  * CGI script
  * WSGI host


## Application Template Scaffolding for Quick Start

* application templates for multiple supported languages and platforms
* install from the command line
* offer a working basis to get you hacking

## JSON & YAML configuration

## Multi-Process Architecture



## Upcoming Features

* Database connectors - databases as WAMP components
* Mult-core and multi-node architecture

For more details about upcoming features, see the [Roadmap](Roadmap).

