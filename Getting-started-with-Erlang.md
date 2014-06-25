# Create an example application

To create a new **Crossbar**.io node and generate a [Erlang](http://www.erlang.org/)/[Erwa](https://github.com/bwegh/erwa)-based "Hello world!" example application:

```shell
crossbar init --template hello:erwa --appdir $HOME/hello
```

This will initialize a new node and application under `$HOME/hello` using the application template `hello:erwa`.

> To get a list of available templates, use `crossbar templates`.

You should see the application template being initialized:

```shell
oberstet@ubuntu1404:~/temp$ crossbar init --template hello:erwa --appdir $HOME/hello
Crossbar.io application directory '/home/oberstet/hello' created
Initializing application template 'hello:erwa' in directory '/home/oberstet/hello'
Creating directory /home/oberstet/hello/.crossbar
Creating directory /home/oberstet/hello/web
Creating directory /home/oberstet/hello/src
Creating directory /home/oberstet/hello/rel
Creating file      /home/oberstet/hello/relx.config
Creating file      /home/oberstet/hello/erlang.mk
Creating file      /home/oberstet/hello/relx
Creating file      /home/oberstet/hello/README.md
Creating file      /home/oberstet/hello/Makefile
Creating file      /home/oberstet/hello/.gitignore
Creating file      /home/oberstet/hello/.crossbar/config.json
Creating file      /home/oberstet/hello/web/index.html
Creating file      /home/oberstet/hello/web/autobahn.min.js
Creating file      /home/oberstet/hello/src/simple_client_sup.erl
Creating file      /home/oberstet/hello/src/simple_client_app.erl
Creating file      /home/oberstet/hello/src/simple_client.erl
Creating file      /home/oberstet/hello/src/simple_client.app.src
Creating file      /home/oberstet/hello/rel/sys.config
Application template initialized

Now build the Erlang/Erwa client by entering 'make', start Crossbar using 'crossbar start' and open http://localhost:8080 in your browser.
```

# Build the example

The Erlang example application needs to be *built*. For this, you (obviously) need Erlang:

```shell
sudo apt-get install erlang
```

and then build the example:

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
oberstet@ubuntu1404:~/hello$ crossbar start
2014-06-25 14:34:25+0200 [Controller  25922] Log opened.
2014-06-25 14:34:25+0200 [Controller  25922] ============================== Crossbar.io ==============================

2014-06-25 14:34:25+0200 [Controller  25922] Crossbar.io 0.9.6 starting
2014-06-25 14:34:26+0200 [Controller  25922] Running on CPython using EPollReactor reactor
2014-06-25 14:34:26+0200 [Controller  25922] Starting from node directory /home/oberstet/hello/.crossbar
2014-06-25 14:34:26+0200 [Controller  25922] Starting from local configuration '/home/oberstet/hello/.crossbar/config.json'
2014-06-25 14:34:26+0200 [Controller  25922] No WAMPlets detected in enviroment.
2014-06-25 14:34:26+0200 [Controller  25922] Starting Router with ID 'worker1' ..
2014-06-25 14:34:26+0200 [Router      25931] Log opened.
2014-06-25 14:34:27+0200 [Router      25931] Running under CPython using EPollReactor reactor
2014-06-25 14:34:27+0200 [Router      25931] Entering event loop ..
2014-06-25 14:34:27+0200 [Controller  25922] Router with ID 'worker1' and PID 25931 started
2014-06-25 14:34:27+0200 [Router      25931] CrossbarWampRawSocketServerFactory starting on 5555
2014-06-25 14:34:27+0200 [Controller  25922] Router 'worker1': transport 'transport1' started
2014-06-25 14:34:27+0200 [Router      25931] Monkey-patched MIME table (0 of 551 entries)
2014-06-25 14:34:27+0200 [Router      25931] Site starting on 8080
2014-06-25 14:34:27+0200 [Controller  25922] Router 'worker1': transport 'transport2' started
2014-06-25 14:34:27+0200 [Controller  25922] Starting Guest with ID 'worker2' ..
2014-06-25 14:34:27+0200 [Controller  25922] GuestWorkerClientProtocol.connectionMade
2014-06-25 14:34:27+0200 [Controller  25922] Guest with ID 'worker2' and PID 25934 started
2014-06-25 14:34:27+0200 [Controller  25922] Guest 'worker2': started
2014-06-25 14:34:27+0200 [Guest       25934] Exec: /home/oberstet/hello/_rel/simple_client/erts-5.10.4/bin/erlexec -noshell -noinput +Bd -boot /home/oberstet/hello/_rel/simple_client/releases/1/simple_client -mode embedded -config /home/oberstet/hello/_rel/simple_client/releases/1/sys.config -args_file /home/oberstet/hello/_rel/simple_client/releases/1/vm.args -- foreground
2014-06-25 14:34:27+0200 [Guest       25934] Root: /home/oberstet/hello/_rel/simple_client
2014-06-25 14:34:27+0200 [Guest       25934] starting client ...
2014-06-25 14:34:27+0200 [Guest       25934] done.
2014-06-25 14:34:27+0200 [Guest       25934] connecting to realm <<"ws.wamp.test">> at "localhost":5555 ...
2014-06-25 14:34:27+0200 [Guest       25934] done (6160936776214079).
2014-06-25 14:34:27+0200 [Guest       25934] subscribe to <<"ws.wamp.test.info">> ...
2014-06-25 14:34:27+0200 [Guest       25934] subscribed (3442813292255383).
2014-06-25 14:34:27+0200 [Guest       25934] register <<"ws.wamp.test.echo">> ...
2014-06-25 14:34:27+0200 [Guest       25934] registered (3608080611563210).
2014-06-25 14:34:27+0200 [Guest       25934] client sucessfully initialized.
2014-06-25 14:34:27+0200 [Guest       25934] If you send me an event on <<"ws.wamp.test.info">> I will call the procedure <<"ws.wamp.test.square">>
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