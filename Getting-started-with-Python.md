# Prerequisites

[CPython](https://www.python.org/) or [PyPy](http://pypy.org/) and [AutobahnPython](https://github.com/tavendo/AutobahnPython) - but those will have been installed with **Crossbar**.io already.

# Create an app

To create a new **Crossbar**.io node and generate a [Python](https://www.python.org/) / [AutobahnPython](https://github.com/tavendo/AutobahnPython) based "Hello world!" example application:

```shell
crossbar init --template hello:python --appdir $HOME/hello
```

This will initialize a new node and application under `$HOME/hello` using the application template `hello:python`.

> To get a list of available templates, use `crossbar templates`.

You should see the application template being initialized:

```shell
oberstet@vbox-ubuntu1310:~$ crossbar init --template hello:python --appdir $HOME/hello
Crossbar.io application directory '/home/oberstet/hello' created
Initializing application template 'hello:python' in directory '/home/oberstet/hello'
Creating directory /home/oberstet/hello/.crossbar
Creating directory /home/oberstet/hello/hello
Creating file      /home/oberstet/hello/MANIFEST.in
Creating file      /home/oberstet/hello/README.md
Creating file      /home/oberstet/hello/setup.py
Creating file      /home/oberstet/hello/.crossbar/config.json
Creating directory /home/oberstet/hello/hello/web
Creating file      /home/oberstet/hello/hello/__init__.py
Creating file      /home/oberstet/hello/hello/hello.py
Creating file      /home/oberstet/hello/hello/web/autobahn.min.js
Creating file      /home/oberstet/hello/hello/web/index.html
Application template initialized

To start your node, run 'crossbar start --cbdir /home/oberstet/hello/.crossbar'
```

# Start the node

Start your new **Crossbar**.io node using:

```shell
cd $HOME/hello
crossbar start
```

You should see the node starting:

```shell
oberstet@vbox-ubuntu1310:~/hello$ crossbar start
2014-06-25 21:19:58+0200 [Controller   4983] Log opened.
2014-06-25 21:19:58+0200 [Controller   4983] ============================== Crossbar.io ==============================
	
2014-06-25 21:19:58+0200 [Controller   4983] Crossbar.io 0.9.6 starting
2014-06-25 21:19:59+0200 [Controller   4983] Running on CPython using EPollReactor reactor
2014-06-25 21:19:59+0200 [Controller   4983] Starting from node directory /home/oberstet/hello/.crossbar
2014-06-25 21:19:59+0200 [Controller   4983] Starting from local configuration '/home/oberstet/hello/.crossbar/config.json'
2014-06-25 21:19:59+0200 [Controller   4983] No WAMPlets detected in enviroment.
2014-06-25 21:19:59+0200 [Controller   4983] Starting Router with ID 'worker1' ..
2014-06-25 21:19:59+0200 [Router       4992] Log opened.
2014-06-25 21:20:00+0200 [Router       4992] Running under CPython using EPollReactor reactor
2014-06-25 21:20:00+0200 [Router       4992] Entering event loop ..
2014-06-25 21:20:00+0200 [Controller   4983] Router with ID 'worker1' and PID 4992 started
2014-06-25 21:20:00+0200 [Controller   4983] Router 'worker1': PYTHONPATH extended
2014-06-25 21:20:00+0200 [Router       4992] Monkey-patched MIME table (0 of 551 entries)
2014-06-25 21:20:00+0200 [Router       4992] Site starting on 8080
2014-06-25 21:20:00+0200 [Controller   4983] Router 'worker1': transport 'transport1' started
2014-06-25 21:20:00+0200 [Controller   4983] Starting Container with ID 'worker2' ..
2014-06-25 21:20:00+0200 [Container    4995] Log opened.
2014-06-25 21:20:01+0200 [Container    4995] Running under CPython using EPollReactor reactor
2014-06-25 21:20:01+0200 [Container    4995] Entering event loop ..
2014-06-25 21:20:01+0200 [Controller   4983] Container with ID 'worker2' and PID 4995 started
2014-06-25 21:20:01+0200 [Controller   4983] Container 'worker2': PYTHONPATH extended
2014-06-25 21:20:01+0200 [Controller   4983] Container 'worker2': component 'component1' started
2014-06-25 21:20:01+0200 [Container    4995] subscribed to topic 'onhello'
2014-06-25 21:20:01+0200 [Container    4995] procedure add2() registered
2014-06-25 21:20:01+0200 [Container    4995] published to 'oncounter' with counter 0
2014-06-25 21:20:02+0200 [Container    4995] published to 'oncounter' with counter 1
2014-06-25 21:20:03+0200 [Container    4995] published to 'oncounter' with counter 2
...
```

# Open the frontend

Open [`http://localhost:8080/`](http://localhost:8080/) in your browser. When you watch the browser's JavaScript console, you should see

> ![](https://raw.githubusercontent.com/crossbario/crossbar/master/docs/shots/hello_python.png)

Hooray! That means: it works;)

You have just watched the Python backend component talking to the JavaScript frontend component and vice-versa. The calls and events were exchanged over [WAMP](http://wamp.ws/) and routed by **Crossbar**.io between the application components.

# Hacking the code

All the Python backend code is in `hello/hello.py` while all the JavaScript frontend code is in `hello/web/index.html`.