
1. Initialize the application template

```console
$ crossbar init --template hello:csharp
```

2. Build the C# application component

Now open `src/Hello/Hello.sln` in Visual Studio by double clicking the file. Go to the menu entry `TOOLS -> Library Package Manager -> Package Manager Console` in Visual Studio and enter:

```
Install-Package WampSharp.Default -Pre
```

Then press F7 to build the solution.

3. Start the Crossbar.io node

Now start the Crossbar.io node:

```console
$ crossbar start
```

You should see the node and the C# WAMP application component starting:

```console
$ crossbar start
2014-10-18 15:27:42+0200 [Controller   5660] Log opened.
2014-10-18 15:27:42+0200 [Controller   5660] ============================== Crossbar.io ==============================

2014-10-18 15:27:42+0200 [Controller   5660] Crossbar.io 0.9.8-5 starting
2014-10-18 15:27:42+0200 [Controller   5660] Running on CPython using IOCPReactor reactor
2014-10-18 15:27:42+0200 [Controller   5660] Starting from node directory c:\Temp\node1\.crossbar
2014-10-18 15:27:42+0200 [Controller   5660] Starting from local configuration 'c:\Temp\node1\.crossbar\config.json'
2014-10-18 15:27:42+0200 [Controller   5660] Warning, could not set process title (setproctitle not installed)
2014-10-18 15:27:43+0200 [Controller   5660] Detected 2 WAMPlets in environment:
2014-10-18 15:27:43+0200 [Controller   5660] WAMPlet clandeck.irc
2014-10-18 15:27:43+0200 [Controller   5660] WAMPlet clandeck.twitter
2014-10-18 15:27:43+0200 [Controller   5660] Starting Router with ID 'worker1' ..
2014-10-18 15:27:43+0200 [Router       5256] Log opened.
2014-10-18 15:27:43+0200 [Router       5256] Warning: could not set worker process title (setproctitle not installed)
2014-10-18 15:27:43+0200 [Router       5256] Running under CPython using IOCPReactor reactor
2014-10-18 15:27:44+0200 [Router       5256] Entering event loop ..
2014-10-18 15:27:44+0200 [Controller   5660] Router with ID 'worker1' and PID 5256 started
2014-10-18 15:27:44+0200 [Controller   5660] Router 'worker1': PYTHONPATH extended
2014-10-18 15:27:44+0200 [Controller   5660] Router 'worker1': realm 'realm1' started
2014-10-18 15:27:44+0200 [Controller   5660] Router 'worker1': role 'role1' started on realm 'realm1'
2014-10-18 15:27:44+0200 [Controller   5660] Router 'worker1': transport 'transport1' started
2014-10-18 15:27:44+0200 [Controller   5660] Starting Guest with ID 'worker2' ..
2014-10-18 15:27:44+0200 [Controller   5660] GuestWorkerClientProtocol.connectionMade
2014-10-18 15:27:44+0200 [Controller   5660] Guest with ID 'worker2' and PID 6028 started
2014-10-18 15:27:44+0200 [Controller   5660] Guest 'worker2': started
2014-10-18 15:27:44+0200 [Router       5256] Site starting on 8080
2014-10-18 15:27:44+0200 [Guest        6028] WampSharp Hello demo starting ...
2014-10-18 15:27:44+0200 [Guest        6028] Connecting to ws://127.0.0.1:8080/ws, realm realm1
2014-10-18 15:27:45+0200 [Guest        6028] subscribed to topic 'onhello'
2014-10-18 15:27:45+0200 [Guest        6028] procedure add2() registered
2014-10-18 15:27:45+0200 [Guest        6028] published to 'oncounter' with counter 0
2014-10-18 15:27:46+0200 [Guest        6028] published to 'oncounter' with counter 1
...
```

Now open your browser at [http://127.0.0.1:8080](http://127.0.0.1:8080) and watch the JavaScript console output.