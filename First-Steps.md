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

***

![](http://partou.se/share/crossbar/404.png)

***


## Testing

Do you like the [[demos|https://demo.crossbar.io]]? You can have them running on your freshly installed **Crossbar.io** installation, too!

Visit the [[demos' Github page|https://github.com/crossbario/crossbardemo]] and follow the instructions. (In case you are using a virtualenv, do not forget to activate its python interpreter)

***
### The text below appears to be outdated, but that's up to Tobias to decide...
 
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