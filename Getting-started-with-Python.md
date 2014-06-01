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

# Open the frontend

Open [`http://localhost:8080/ws`](http://localhost:8080/ws) in your browser.

