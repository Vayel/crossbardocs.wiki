# Create an app

To create a new **Crossbar**.io node and generate a Python-based "Hello world!" example application:

```shell
crossbar init --template hello:python --appdir $HOME/cbtest_hello
```

You should see the application template being initialized:

```shell
Crossbar.io application directory '/home/oberstet/cbtest_hello' created
Initializing application template 'hello:python'
Creating directory /home/oberstet/cbtest_hello/.crossbar
Creating directory /home/oberstet/cbtest_hello/hello
Creating file      /home/oberstet/cbtest_hello/MANIFEST.in
Creating file      /home/oberstet/cbtest_hello/README.md
Creating file      /home/oberstet/cbtest_hello/setup.py
Creating file      /home/oberstet/cbtest_hello/.crossbar/config.json
Creating directory /home/oberstet/cbtest_hello/hello/web
Creating file      /home/oberstet/cbtest_hello/hello/__init__.py
Creating file      /home/oberstet/cbtest_hello/hello/hello.py
Creating file      /home/oberstet/cbtest_hello/hello/web/autobahn.min.js
Creating file      /home/oberstet/cbtest_hello/hello/web/index.html
Application template initialized

To start your node, run 'crossbar start --cbdir /home/oberstet/cbtest_hello/.crossbar'
```

# Start the node

Start your new **Crossbar**.io node using:

```shell
crossbar start --cbdir $HOME/cbtest_hello/.crossbar
```

You should see the node starting:

```shell
2014-06-01 22:37:18+0200 [Controller   4347] Log opened.
2014-06-01 22:37:18+0200 [Controller   4347] ============================== Crossbar.io ==============================
	
2014-06-01 22:37:18+0200 [Controller   4347] Crossbar.io 0.9.4 starting
2014-06-01 22:37:19+0200 [Controller   4347] Running on CPython using EPollReactor reactor
2014-06-01 22:37:19+0200 [Controller   4347] Starting from node directory /home/oberstet/cbtest_hello/.crossbar
2014-06-01 22:37:19+0200 [Controller   4347] Starting from local configuration '/home/oberstet/cbtest_hello/.crossbar/config.json'
2014-06-01 22:37:19+0200 [Controller   4347] No WAMPlets detected in enviroment.
2014-06-01 22:37:19+0200 [Controller   4347] Starting Router with ID 'worker1' ..
2014-06-01 22:37:19+0200 [Router       4350] Log opened.
2014-06-01 22:37:20+0200 [Router       4350] Running under CPython using EPollReactor reactor
2014-06-01 22:37:20+0200 [Router       4350] Entering event loop ..
2014-06-01 22:37:20+0200 [Controller   4347] Router with ID 'worker1' and PID 4350 started
2014-06-01 22:37:20+0200 [Controller   4347] Router 'worker1': PYTHONPATH extended
2014-06-01 22:37:20+0200 [Controller   4347] Router 'worker1': component 'component1' started
2014-06-01 22:37:20+0200 [Router       4350] Site starting on 8080
2014-06-01 22:37:20+0200 [Controller   4347] Router 'worker1': transport 'transport1' started
...
```

# Open the frontend

Open [`http://localhost:8080/`](http://localhost:8080/) in your browser. When you open the browser's JavaScript console, you should see

![](https://raw.githubusercontent.com/crossbario/crossbar/master/docs/shots/hello_python.png)
