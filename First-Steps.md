This will install the `crossbar` command. To get help on **Crossbar**.io, type:

	crossbar --help

## Initializing a node

**Crossbar**.io runs from a node directory, which you can initialize

```
cd ~
mkdir test1
cd test1
crossbar init
```

This will create a `.crossbar` directory within the node directory `test1` which holds **Crossbar**.io node information, including a node configuration file `.crossbar/config.json`.


## Starting a node

To start your **Crossbar**.io node:

```
cd ~/test1
crossbar start
```

**Crossbar**.io will log the starting of the node:

```
$ crossbar start
2014-03-04 15:23:05+0100 [-] Log opened.
2014-03-04 15:23:05+0100 [-] Crossbar.io 0.9.0-5 node starting
2014-03-04 15:23:06+0100 [-] Worker forked with PID 4868
2014-03-04 15:23:07+0100 [-] Worker 4868: Router started
2014-03-04 15:23:07+0100 [-] Worker 4868: Class 'crossbar.demo.TimeService' (1) started in realm 'realm1'
2014-03-04 15:23:07+0100 [-] Worker 4868: Class 'crossbar.demo.TickService' (2) started in realm 'realm1'
2014-03-04 15:23:07+0100 [-] Worker 4868: Transport web/tcp:8080 (1) started
...
```

Open **http://localhost:8080** in your browser. You should see a 404 page rendered by **Crossbar**.io. Which means: it works!

To create a new **Crossbar**.io node and start it:

```
cd $HOME
mkdir cb1
cd cb1
crossbar init
crossbar start
```

You should see **Crossbar**.io starting (when running on PyPy, give it 10-20s to start):

```
ubuntu@ip-10-229-126-122:~/cb1$ crossbar start
2014-03-19 10:18:39+0000 [Controller 20668] Log opened.
2014-03-19 10:18:39+0000 [Controller 20668] ============================== Crossbar.io ==============================

2014-03-19 10:18:39+0000 [Controller 20668] Crossbar.io 0.9.1 node starting
2014-03-19 10:18:44+0000 [Controller 20668] Worker PID 20674 process connected
2014-03-19 10:18:45+0000 [Worker 20674] Log opened.
2014-03-19 10:18:45+0000 [Worker 20674] Starting from node directory /home/ubuntu/cb1/.crossbar.
2014-03-19 10:18:49+0000 [Worker 20674] Running on EPollReactor reactor.
2014-03-19 10:18:49+0000 [Worker 20674] Entering event loop ..
2014-03-19 10:18:49+0000 [Worker 20674] Connected to node router.
2014-03-19 10:18:49+0000 [Worker 20674] Procedures registered.
2014-03-19 10:18:50+0000 [Controller 20668] Worker 20674: Router started (101)
2014-03-19 10:18:50+0000 [Controller 20668] Worker 20674: Realm started on router 101 (None)
2014-03-19 10:18:50+0000 [Controller 20668] Worker 20674: Class 'crossbar.demo.TimeService' (1) started in realm 'realm1' on router 101
2014-03-19 10:18:50+0000 [Controller 20668] Worker 20674: Class 'crossbar.demo.TickService' (2) started in realm 'realm1' on router 101
2014-03-19 10:18:50+0000 [Worker 20674] Site starting on 8080
2014-03-19 10:18:50+0000 [Worker 20674] Starting factory <twisted.web.server.Site instance at 0x0000000005602060>
2014-03-19 10:18:50+0000 [Controller 20668] Worker 20674: Transport web/tcp (1) started on router 101
...
```

**Crossbar**.io will have started two processes:

```
ubuntu@ip-10-34-229-238:~/cb1$ pgrep -fli crossbar
13743 Crossbar.io Node Controller
13748 Crossbar.io Worker
```

Now open `http://localhost:8080` in your browser. You should see a 404 page rendered by Crossbar.io


## Testing

The demo configuration `.crossbar/config.json` created for **Crossbar**.io will automatically start two [demo application components](https://github.com/crossbario/crossbar/blob/master/crossbar2/crossbar/demo.py) in **realm1**:

 * **crossbar.demo.TimeService**
 * **crossbar.demo.TickService**

The **TimeService** component provides a procedure `com.timeservice.now` which takes no parameters and returns the current time.

The **TickService** component publishes an event every second on the topic `com.myapp.topic1`.

You can test the application components from the JavaScript frontends:

  * [Timeservice Frontend](https://github.com/tavendo/AutobahnPython/blob/master/examples/twisted/wamp/basic/rpc/timeservice/frontend.html)
  * [Ticker Frontend](https://github.com/tavendo/AutobahnPython/blob/master/examples/twisted/wamp/basic/pubsub/basic/frontend.html)

## Where to go

Check out more examples from [here](https://github.com/tavendo/AutobahnPython/tree/master/examples/twisted/wamp/basic). All those examples work unmodified with **Crossbar**.io and illustrate various features of WAMP RPC and PubSub.

Read more documentation on the [Wiki](https://github.com/crossbario/crossbar/wiki).