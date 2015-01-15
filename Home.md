<<<<<<< HEAD
Welcome to the [**Crossbar**.io](http://crossbar.io) documentation. Jump into the **[Quick Start](Quick Start)** or read more ..

## Introduction

* [Introduction](Introduction)
* [Application Scenarios](Application Scenarios)
* [Crossbar.io Architecture](Architecture)
* [Why WAMP?](http://wamp.ws/why/)
* [Features](Features)
* [Roadmap](Roadmap)
* [FAQ](FAQ)
* [Examples](Examples)

## Getting Started

* [Quick Start](Quick Start)
* [The Command Line](The Command Line)
* [Application Templates](Application Templates)


### Choose your Weapon

* [Overview](Choose your Weapon)
* [Getting started with Python](Getting started with Python)
* [Getting started with NodeJS](Getting started with NodeJS)
* [Getting started with C++](Getting started with Cplusplus)
* [Getting started with Erlang](Getting started with Erlang)
* [Getting started with PHP](Getting started with PHP)
* [Getting started with C#](Getting-started-with-CSharp)
* [Getting started with Java](Getting-started-with-Java)
* [Getting started with Tessel](Getting-started-with-Tessel)

### Installation

* [Local Installation](Local Installation)
  * [Installation on Linux](Installation on Linux)
  * [Installation on FreeBSD](Installation on FreeBSD)
  * [Installation on Mac OS X](Installation on Mac OS X)
  * [Installation on Windows](Installation on Windows)
  * [Installation from Source](Installation from Source)
  * [Installation on the RaspberryPi](Installation on the RaspberryPi)
* [Setup in the Cloud](Setup in the Cloud)
  * [Setup on Microsoft Azure](Setup on Microsoft Azure)
  * [Setup on Amazon EC2](Setup on Amazon EC2)
  * [Setup on Heroku](Setup on Heroku)
* [Updating from the Repository](Updating from the Repository)
=======
Welcome to the Crossbar.io documentation!
>>>>>>> intro_page

This page links to content answering fundamental questions regarding Crossbar.io.

The 

[Table of Contents](TOC) 

gives an overview of the full contents of the documentation.

## What is Crossbar.io?

Crossbar.io is a unified application router. It routes RPCs and PubSub events between application components/microservices using the Web Application Messaging Protocol (WAMP), enabling distributed, cross-platform, polyglot applications.

The [landing page of the project website](http://crossbar.io) is the best place to get a quick overview, including some code and links to live demos.

You may also want to take a look at the [WAMP project page](http://wamp.ws/why) to learn more about the motivation behind the protocol.


## What can I do with Crossbar.io?

With Crossbar.io you can develop distributed, cross-platform, polyglot applications with loosely coupled components/microservices. Microservices can run on anything from embedded devices to servers. All microservices can publish events, subscribe to topics, register and call procedures. 

* [[Application Scenarios]] shows some of the possibilities.
* [Live Demos](https://demo.crossbar.io/) present some browser frontends (mostly focussing on PubSub)
* [Feature List](Features) gives an overview of the capabilities, and the
* [[Roadmap]] shows were the project is going. Many new features are coming in 2015!


## Installation Options

Crossbar.io runs pretty much anywhere you can install Python. There are guides for

* [[Local Installation]] 
* [[Setup in the Cloud]]

## Language Options

You can implement components/microservices for a WAMP/Crossbar.io application in any language and platform for which a WAMP client library exists. To get you started in your language of choice, we have guides for

* [Python](Getting started with Python)
* [C++](Getting started with Cplusplus)
* [Erlang](Getting started with Erlang)
* [PHP](Getting started with PHP)
* [C#](Getting-started-with-CSharp)
* [Java](Getting-started-with-Java)
* [JavaScript/Browser](Getting started with JavaScript in the browser)
* [JavaScript/Node.js](Getting started with NodeJS)#
* [JavaScript/Tessel](Getting-started-with-Tessel)


## Programming

Some more information about Programming in WAMP can be found under

[Programming](Programming)

## Administration

The default configuration is intended for development purposes, and is maximally permissive. 

* [Configuration] covers configuring the basics of Crossbar.io, e.g. realms, transports and workers.
* [Going to Production] covers security issues and fine-tuning of advanced options.

## Support

For questions not covered in this documentation, your first stop should be the 

[mailing list](http://www.websocket.org/quantum.html)

or the 

IRC channel (freenode/autobahn) 

You can also reach us on Twitter 

[@crossbario](https://twitter.com/crossbario) 

(though 140 characters is not the best for asking programming questions).

## The WAMP ecosystem

Crossbar.io is part of the wider WAMP ecosystem, which consists of client libraries for multiple languages, as well as other WAMP router implementations. For an overview see the 

[WAMP implementations page](http://wamp.ws/implementations/)


## Contributing

This is an open source project, and all kinds of contributions are highly welcome.

You could:

* fix & extend the documentation on the [GitHub wiki](https://github.com/crossbario/crossbar/wiki)
* add code examples for specific features, or adapt an existing example for another language (send a pull request to the [Examples repo](https://github.com/crossbario/crossbarexamples))
* contribute to Crossbar.io itself - see [these instructions](Contributing to the project)



