To install **Crossbar**.io together with [PyPy](http://pypy.org/) on Linux, follow this recipe. This was tested on Ubuntu 13.10 desktop and on Amazon EC2 with Ubuntu 13.10 server, both 64 bit.

Check your kernel version (for multi-core support, you will need at least Linux Kernel 3.9):

```
sudo -r
```

Optionally, update your system:

```
sudo apt-get update
```

Install development tools (if you don't have those):

```
sudo apt-get install build-essential
sudo apt-get install libssl-dev
```

Then install PyPy:

```
cd $HOME
wget https://bitbucket.org/pypy/pypy/downloads/pypy-2.2.1-linux64.tar.bz2
tar xvjf pypy-2.2.1-linux64.tar.bz2
export PATH=$HOME/pypy-2.2.1-linux64/bin:${PATH}
wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
pypy get-pip.py
```
> If you run into troubles with above binary distribution, you might also try [this](https://github.com/squeaky-pl/portable-pypy).

And install **Crossbar**.io:

```
pip install crossbar
```

To check the installation:

```
oberstet@corei7ub1310:~$ crossbar version

Crossbar.io software versions:

Crossbar.io     : 0.9.1
Autobahn        : 0.8.5
Twisted         : 13.2.0-EPollReactor
Python          : 2.7.3
UTF8 Validator  : autobahn
XOR Masker      : autobahn
```

To start **Crossbar**.io

```
cd $HOME
mkdir cb1
cd cb1
crossbar init
crossbar start
```

You should see **Crossbar**.io starting (give it 10-20s to start):

```
oberstet@corei7ub1310:~/cb1$ crossbar start
2014-03-13 18:18:08+0100 [-] Log opened.
2014-03-13 18:18:08+0100 [-] Crossbar.io 0.9.1 node starting
2014-03-13 18:18:09+0100 [-] WampWebSocketServerFactory starting on 9000
2014-03-13 18:18:09+0100 [-] Starting factory <autobahn.twisted.websocket.WampWebSocketServerFactory instance at 0x0000000005d7c160>
2014-03-13 18:18:09+0100 [-] Log opened.
2014-03-13 18:18:11+0100 [-] Worker 3255: starting at node directory /home/oberstet/cb1/.crossbar on EPollReactor ..
2014-03-13 18:18:11+0100 [-] Worker 3255: entering event loop ..
2014-03-13 18:18:11+0100 [-] Worker 3255: Connected to node router.
2014-03-13 18:18:11+0100 [-] Worker 3255: Procedures registered.
2014-03-13 18:18:11+0100 [-] Worker 3255: Router started (101)
2014-03-13 18:18:11+0100 [-] Worker 3255: Realm started on router 101 (None)
2014-03-13 18:18:11+0100 [-] Worker 3255: Class 'crossbar.demo.TimeService' (1) started in realm 'realm1' on router 101
2014-03-13 18:18:11+0100 [-] Worker 3255: Class 'crossbar.demo.TickService' (2) started in realm 'realm1' on router 101
2014-03-13 18:18:11+0100 [-] Site starting on 8080
2014-03-13 18:18:11+0100 [-] Starting factory <twisted.web.server.Site instance at 0x0000000006f4f7a0>
2014-03-13 18:18:11+0100 [-] Worker 3255: Transport web/tcp (1) started on router 101
...
```

Now open `http://localhost:8080` in your browser.

**Crossbar**.io will have started two processes:

```
ubuntu@ip-10-34-229-238:~/scm/crossbar/crossbar2$ pgrep -lf Crossbar
13743 Crossbar.io Node Controller
13748 Crossbar.io Worker
```
