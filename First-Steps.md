## The command line

**Crossbar**.io comes as a command line tool `crossbar` which works identical across all supported platforms.

To get help, type

```console
$ crossbar --help
```

which should log 

```console
usage: crossbar [-h] [-d] [--reactor {select,poll,epoll,kqueue,iocp}]
                {version,init,templates,start,check} ...

Crossbar.io - Polyglot application router - http://crossbar.io

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           Debug on.
  --reactor {select,poll,epoll,kqueue,iocp}
                        Explicit Twisted reactor selection

commands:
  {version,init,templates,start,check}
                        Crossbar.io command to run
    version             Print software versions.
    init                Initialize a new Crossbar.io node.
    templates           List templates available for initializing a new
                        Crossbar.io node.
    start               Start a Crossbar.io node.
    check               Check a Crossbar.io node`s local configuration file.
```

The `crossbar` tool has multiple subcommands, and you can get help on those also, e.g.

```console
$ crossbar init --help
```

which logs

```console
usage: crossbar init [-h] [--template TEMPLATE] [--appdir APPDIR]

optional arguments:
  -h, --help           show this help message and exit
  --template TEMPLATE  Template for initialization
  --appdir APPDIR      Application base directory where to create app and node
                       from template.
```

## Initializing a Node

**Crossbar**.io runs from a node directory. The node directory, usually `.crossbar`, contains a node configuration file `.crossbar/config.json` and other data such as log files. It is for internal use, and you should not add or modify files other than the `config.json`.

You can initialize a new node by doing:

```console
$ crossbar init --template default --appdir node1
```

which logs

```console
Crossbar.io application directory 'node1' created
Initializing application template 'default'
Creating directory c:\Users\oberstet\node1\.crossbar
Creating file      c:\Users\oberstet\node1\.crossbar\config.json
Application template initialized

To start your node, run 'crossbar start --cbdir c:\Users\oberstet\node1\.crossbar'
```

In this example, `c:\Users\oberstet\node1\.crossbar` is the **Crossbar**.io *node directory*.

The initialization above was done using the default template. Node templates are a quick and easy way of creating a new node. There are additional templates besides the basic default one. Some of these create working sample application for a specific language.

You can list the available templates by doing:

```console
$ crossbar templates
```

which, at the time of writing, logs:

```console
Available Crossbar.io node templates:

  hello:nodejs         A minimal NodeJS WAMP application hosted in a router and a HTML5 client.
  default              A WAMP router speaking WebSocket plus Web server.
  pusher               A WAMP router with a HTTP gateway for pushing events.
  hello:cpp            A minimal C++11/AutobahnCpp WAMP application hosted in a router and a HTML5 client.
  hello:php            A minimal PHP/Thruway WAMP application hosted in a router and a HTML5 client.
  hello:python         A minimal Python WAMP application hosted in a router and a HTML5 client.
  hello:erlang         A minimal Erlang/Erwa WAMP application hosted in a router and a HTML5 client.
```


## Starting a Node

To start your **Crossbar**.io node:

```
cd node1
crossbar start
```

In this case, **Crossbar**.io has automatically detected the node directory by its canonical name `.crossbar` and used the configuration `.crossbar/config.json`.

You can set a different node directory via the command line option `--cbdir` or via an environment variable `CROSSBAR_DIR`.

When **Crossbar**.io starts, it'll give you some log output:

```
oberstet@THINKPAD-T410S ~/node1
$ crossbar start
2014-06-03 22:09:53+0200 [Controller   4332] Log opened.
2014-06-03 22:09:53+0200 [Controller   4332] ============================== Crossbar.io ==============================

2014-06-03 22:09:53+0200 [Controller   4332] Crossbar.io 0.9.4 starting
2014-06-03 22:09:55+0200 [Controller   4332] Running on CPython using IOCPReactor reactor
2014-06-03 22:09:55+0200 [Controller   4332] Starting from node directory c:\Users\oberstet\node1\.crossbar
2014-06-03 22:09:55+0200 [Controller   4332] Starting from local configuration 'c:\Users\oberstet\node1\.crossbar\config.json'
2014-06-03 22:09:55+0200 [Controller   4332] Warning, could not set process title (setproctitle not installed)
2014-06-03 22:09:55+0200 [Controller   4332] Detected 2 WAMPlets in environment:
2014-06-03 22:09:55+0200 [Controller   4332] WAMPlet votegame.backend
2014-06-03 22:09:55+0200 [Controller   4332] WAMPlet wamplet1.component1
2014-06-03 22:09:55+0200 [Controller   4332] Starting Router with ID 'worker1' ..
2014-06-03 22:09:55+0200 [Router       2044] Log opened.
2014-06-03 22:09:55+0200 [Router       2044] Warning: could not set worker process title (setproctitle not installed)
2014-06-03 22:09:57+0200 [Router       2044] Running under CPython using IOCPReactor reactor
2014-06-03 22:09:57+0200 [Router       2044] Entering event loop ..
2014-06-03 22:09:57+0200 [Controller   4332] Router with ID 'worker1' and PID 2044 started
2014-06-03 22:09:57+0200 [Router       2044] Monkey-patched MIME table (0 of 389 entries)
2014-06-03 22:09:57+0200 [Router       2044] Site starting on 8080
2014-06-03 22:09:57+0200 [Controller   4332] Router 'worker1': transport 'transport1' started
...
```

Open **http://localhost:8080** in your browser. You should see a 404 page rendered by **Crossbar**.io. Which means: it works!

![Crossbar.io 404 page](https://raw.githubusercontent.com/wiki/crossbario/crossbar/images/gen/shots/crossbar_404.png)
