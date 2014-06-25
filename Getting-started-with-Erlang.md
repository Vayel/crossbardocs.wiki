# Prerequisites

Install [Erlang](http://www.erlang.org/):

```shell
sudo apt-get install erlang
```

# Create an example application

To create a new **Crossbar**.io node and generate a [Erlang](http://www.erlang.org/) / [Erwa](https://github.com/bwegh/erwa) based "Hello world!" example application:

```shell
crossbar init --template hello:erwa --appdir $HOME/hello
```

This will initialize a new node and application under `$HOME/hello` using the application template `hello:erwa`.

> To get a list of available templates, use `crossbar templates`.

You should see the application template being initialized:

```shell
oberstet@vbox-ubuntu1310:~$ crossbar init --template hello:erlang --appdir $HOME/hello
Crossbar.io application directory '/home/oberstet/hello' created
Initializing application template 'hello:erlang' in directory '/home/oberstet/hello'
Creating directory /home/oberstet/hello/web
Creating directory /home/oberstet/hello/.crossbar
Creating directory /home/oberstet/hello/src
Creating directory /home/oberstet/hello/rel
Creating file      /home/oberstet/hello/erlang.mk
Creating file      /home/oberstet/hello/.gitignore
Creating file      /home/oberstet/hello/README.md
Creating file      /home/oberstet/hello/relx.config
Creating file      /home/oberstet/hello/Makefile
Creating file      /home/oberstet/hello/web/autobahn.min.js
Creating file      /home/oberstet/hello/web/index.html
Creating file      /home/oberstet/hello/.crossbar/config.json
Creating file      /home/oberstet/hello/src/crossbar_client.erl
Creating file      /home/oberstet/hello/src/crossbar_client_sup.erl
Creating file      /home/oberstet/hello/src/crossbar_client_app.erl
Creating file      /home/oberstet/hello/src/crossbar_client.app.src
Creating file      /home/oberstet/hello/rel/sys.config
Application template initialized

Now build the Erlang/Erwa client by entering 'make', start Crossbar using 'crossbar start' and open http://localhost:8080 in your browser.
```

# Build the example

To build the example:

```shell
cd $HOME/hello
make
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
2014-06-25 23:32:54+0200 [Controller   7097] Log opened.
2014-06-25 23:32:54+0200 [Controller   7097] ============================== Crossbar.io ==============================
	
2014-06-25 23:32:54+0200 [Controller   7097] Crossbar.io 0.9.6 starting
2014-06-25 23:32:55+0200 [Controller   7097] Running on CPython using EPollReactor reactor
2014-06-25 23:32:55+0200 [Controller   7097] Starting from node directory /home/oberstet/hello/.crossbar
2014-06-25 23:32:56+0200 [Controller   7097] Starting from local configuration '/home/oberstet/hello/.crossbar/config.json'
2014-06-25 23:32:56+0200 [Controller   7097] No WAMPlets detected in enviroment.
2014-06-25 23:32:56+0200 [Controller   7097] Starting Router with ID 'worker1' ..
2014-06-25 23:32:56+0200 [Router       7106] Log opened.
2014-06-25 23:32:57+0200 [Router       7106] Running under CPython using EPollReactor reactor
2014-06-25 23:32:57+0200 [Router       7106] Entering event loop ..
2014-06-25 23:32:57+0200 [Controller   7097] Router with ID 'worker1' and PID 7106 started
2014-06-25 23:32:57+0200 [Router       7106] CrossbarWampRawSocketServerFactory starting on 5555
2014-06-25 23:32:57+0200 [Controller   7097] Router 'worker1': transport 'transport1' started
2014-06-25 23:32:57+0200 [Router       7106] Monkey-patched MIME table (0 of 551 entries)
2014-06-25 23:32:57+0200 [Router       7106] Site starting on 8080
2014-06-25 23:32:57+0200 [Controller   7097] Router 'worker1': transport 'transport2' started
2014-06-25 23:32:57+0200 [Controller   7097] Starting Guest with ID 'worker2' ..
2014-06-25 23:32:57+0200 [Controller   7097] GuestWorkerClientProtocol.connectionMade
2014-06-25 23:32:57+0200 [Controller   7097] Guest with ID 'worker2' and PID 7110 started
2014-06-25 23:32:57+0200 [Controller   7097] Guest 'worker2': started
2014-06-25 23:32:57+0200 [Guest        7110] Exec: /home/oberstet/hello/_rel/crossbar_client/erts-5.10.2/bin/erlexec -noshell -noinput +Bd -boot /home/oberstet/hello/_rel/crossbar_client/releases/1/crossbar_client -mode embedded -config /home/oberstet/hello/_rel/crossbar_client/releases/1/sys.config -args_file /home/oberstet/hello/_rel/crossbar_client/releases/1/vm.args -- foreground
2014-06-25 23:32:57+0200 [Guest        7110] Root: /home/oberstet/hello/_rel/crossbar_client
2014-06-25 23:32:58+0200 [Guest        7110] starting client ... done.
2014-06-25 23:32:58+0200 [Guest        7110] connecting to realm <<"realm1">> at "localhost":5555 ...
2014-06-25 23:32:58+0200 [Guest        7110] done (1309258613243581).
2014-06-25 23:32:58+0200 [Guest        7110] subscribe to <<"com.example.onhello">> ...
2014-06-25 23:32:58+0200 [Guest        7110] subscribed (3068871086277393).
2014-06-25 23:32:58+0200 [Guest        7110] register <<"com.example.add2">> ...
2014-06-25 23:32:58+0200 [Guest        7110] registered (8274624887582561).
2014-06-25 23:32:58+0200 [Guest        7110] starting the timer ...
2014-06-25 23:32:58+0200 [Guest        7110] done
2014-06-25 23:32:58+0200 [Guest        7110] client sucessfully initialized.
2014-06-25 23:32:59+0200 [Guest        7110] tick
2014-06-25 23:32:59+0200 [Guest        7110] mul2() error no_such_procedure
2014-06-25 23:33:00+0200 [Guest        7110] tick
...
```

The Crossbar example configuration has started a WAMP router and a guest worker running the Erlang/Erwa based application component. It also runs a Web server for serving static Web content.


# Open the frontend

Open [`http://localhost:8080/`](http://localhost:8080/) (or wherever Crossbar runs) in your browser. When you watch the browser's JavaScript console, you should see

> ![](https://raw.githubusercontent.com/crossbario/crossbar/master/docs/shots/hello_erwa.png)

Hooray! That means: it works;)

You have just called a Erlang procedure from JavaScript running in the browser. The call was transferred via WAMP, and routed by **Crossbar**.io between the application front- and backend components.

# Hacking the code

All the Erlang backend code is in files within the `src` directory. All the JavaScript frontend code is in `web/index.html`.