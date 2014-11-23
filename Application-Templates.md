## Intro

Crossbar offers the possibility to initialize a Crossbar instance using an **application template**. Using these, on startup Crossbar runs a small demo application which allows you to check that everything is working properly and gives you a basis for hacking your own applications. 

## Available Templates

Once you've installed Crossbar, you can get a list of the available application templates by doing

```sh
crossbar templates
```

There are templates which demonstrate particular features (e.g. longpoll, flash fallback for Websocket support), and templates to get you started using your language of choice.

### 'Hello' demo

Hello demonstrates both RPC and PubSub functionality. A backend offers a simple addition as a procedure to be called, and publishes a counter as a PubSub event. A HTML5 frontend, served by Crossbar's integrated Web server, calls the procedure, and subscribes to the counter event.

The backend is available for the following languages & runtimes:

* Python (using [Autobahn|Python](http://autobahn.ws/python))
* Node.js (using [Autobahn|JS](http://autobahn.ws/js))
* C++ (using [Autobahn|CPP](http://autobahn.ws/cpp))
* C# (using [WampSharp](https://github.com/Code-Sharp/WampSharp))
* Erlang (using [Erwa](https://github.com/bwegh/erwa))
* PHP (using [Thruway](https://github.com/voryx/Thruway))

### 'Votes' demo

The Votes demo is a simple application which allows the user to vote for one of a set of flavors of ice cream in a browser, with votes synched across all connected browser clients. 

The backend for this is available for

* Python (using Autobahn|Python)
* Node.js (using Autobahn|JS)
* the browser (using Autobahn|JS)

The browser backend allows you to test Crossbar/WAMP without any additional installations. It is also a good illustration for the fact that you can distribute application functionality freely within WAMP applications: browser clients, like all WAMP clients, can provide callable procedures in addition to subscribing, publishing and calling procedures.

### Feature demos

The following feature demo application templates are available:

* **Pusher**: Create PubSub events by pushing to a HTTP REST endpoint.
* **Longpoll**: use WAMP over longpoll in older browsers without WebSocket support
* **Flash**: use Flash player WebSocket fallback in older browsers without WebSocket support


### Demo set

In addition to the small demos, there is a bigger demo set which you can install using the `demos` option. These are demos mostly illustrating PubSub functionality which were mostly created during the development of a previous version of Crossbar. 

They require the installation of an additional Python package (`pip install crossbardemo`).

Due to their heritage, these may not always provide the best guidance for how to do HTML5/WAMP applications.


## Initializing an application template

To initialize a Crossbar instance with an application template, do

```sh
crossbar init --template [template-name]
```

This creates the Crossbar configuration and copies the necessary files into the present directory. 

You can additionally use the option to create a subdirectory and to do the initialization in this

```sh
crossbar init --template [template-name] --appdir [name-of-subdirectory]
```

Once you've initialized the Crossbar instance, depending on the template, you may have to do some additional, language-dependent setup for the backend component. You'll find instructions for this in the console output of the above init command.

After you've finished with setup, you can start Crossbar.io it from within the directory by

```sh
crossbar start
```

Once Crossbar has started, with any application template which includes a HTML5 client, you can access this under `http://localhost:8080`.
