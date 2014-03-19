To install **Crossbar**.io together with [PyPy](http://pypy.org/) on Linux, follow this recipe.

This was tested on Ubuntu 13.10 desktop and on Amazon EC2 with Ubuntu 13.10 server, both 64 bit.

Check your kernel version (for multi-core support, you will need at least Linux Kernel 3.9):

```
ubuntu@ip-10-229-126-122:~$ uname -r
3.11.0-15-generic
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

Then install PyPy and [pip](http://pip.readthedocs.org/en/latest/installing.html):

```
cd $HOME
wget https://bitbucket.org/pypy/pypy/downloads/pypy-2.2.1-linux64.tar.bz2
tar xvjf pypy-2.2.1-linux64.tar.bz2
export PATH=$HOME/pypy-2.2.1-linux64/bin:${PATH}
wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
pypy get-pip.py
```
> If you run into troubles with above binary distribution, you might also try [this](https://github.com/squeaky-pl/portable-pypy).

Add the following to `$HOME/.profile`:

```
export PATH=$HOME/pypy-2.2.1-linux64/bin:${PATH}
```

and

```
source $HOME/.profile
```

Now install **Crossbar**.io:

```
pip install crossbar
```

To check the installation:

```
ubuntu@ip-10-229-126-122:~$ crossbar version

Crossbar.io software versions:

Crossbar.io     : 0.9.1
Autobahn        : 0.8.5
Twisted         : 13.2.0-EPollReactor
Python          : 2.7.3
UTF8 Validator  : autobahn
XOR Masker      : autobahn
```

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
ubuntu@ip-10-34-229-238:~/cb1$ pgrep -lf Crossbar
13743 Crossbar.io Node Controller
13748 Crossbar.io Worker
```

Now open `http://localhost:8080` in your browser. You should see a 404 page rendered by Crossbar.io

