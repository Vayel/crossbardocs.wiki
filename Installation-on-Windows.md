We provide a bundle with binary installers for Windows for convenience [here](http://crossbar.io.s3.amazonaws.com/download/crossbar_deps_py27_win32.zip). For building yourself, see [here](https://github.com/oberstet/scratchbox/wiki/Creating-Windows-Installers-for-Python-Extension-Packages).

The binaries are setting up the latest Python 2.7 32-bit (which we recommend for both Windows 32-bit and Windows 64-bit).

Download and unpack the [bundle](http://crossbar.io.s3.amazonaws.com/download/crossbar_deps_py27_win32.zip), and then install the following **required packages**:

1. [Python](http://www.python.org/)
2. [pip](https://pypi.python.org/pypi/pip)
3. [Microsoft Visual C++ 2008 Redistributable](http://www.microsoft.com/en-us/download/details.aspx?id=29)
4. [OpenSSL](http://www.openssl.org/related/binaries.html)
5. [cffi](https://pypi.python.org/pypi/cffi)
6. [cryptography](https://pypi.python.org/pypi/cryptography)
7. [pyOpenSSL](https://pypi.python.org/pypi/pyOpenSSL)
8. [zope.interface](https://pypi.python.org/pypi/zope.interface/)
9. [Twisted](http://www.twistedmatrix.com/)
10. [msgpack-python](https://pypi.python.org/pypi/msgpack-python)
11. [psutil](https://pypi.python.org/pypi/psutil)
12. [pywin32](http://sourceforge.net/projects/pywin32/)

**Optionally**, for higher performance, install:

1. [wsaccel](https://pypi.python.org/pypi/wsaccel/)
32. [ujson](https://pypi.python.org/pypi/ujson)

**Optionally**, for Oracle and/or PostgreSQL integration, install:

1. [cx_Oracle](http://cx-oracle.sourceforge.net/)
2. [psycopg2](https://pypi.python.org/pypi/psycopg2/)

Note that for Oracle you will need Oracle database drivers installed as well.

> Make sure you have `C:\Python27\` and `C:\Python27\Scripts` on your `PATH`.

Open a Windows command shell and then install [Crossbar.io](https://pypi.python.org/pypi/crossbar/) by doing:

    pip install crossbar

This should install **Crossbar**.io from the Python Package Index and all non-binary dependencies automatically.

To upgrade **Crossbar**.io to a new version:

    pip install --upgrade crossbar

To test the installation, open a Windows command shell and type

    crossbar version

This should print **Crossbar**.io software versions:

```
Crossbar.io software versions:

Crossbar.io     : 0.9.3
Autobahn        : 0.8.8
Twisted         : 13.2.0-IOCPReactor
Python          : 2.7.6
UTF8 Validator  : wsaccel-0.6.2
XOR Masker      : wsaccel-0.6.2
```

To create a new **Crossbar**.io node and start it:

```
cd C:\Temp
mkdir cb1
cd cb1
crossbar init
crossbar start
```

You should see Crossbar.io starting (when running on PyPy, give it 10-20s to start):

```
2014-04-20 17:44:36+0200 [Controller   1612] Log opened.
2014-04-20 17:44:36+0200 [Controller   1612] ============================== Crossbar.io ==============================

2014-04-20 17:44:36+0200 [Controller   1612] Crossbar.io 0.9.3 node starting
2014-04-20 17:44:37+0200 [Controller   1612] Warning, could not set process title (setproctitle not installed)
2014-04-20 17:44:37+0200 [Controller   1612] WAMPlet detected: wamplet1.component1
2014-04-20 17:44:37+0200 [Controller   1612] WAMPlet detected: votegame.backend
2014-04-20 17:44:37+0200 [Controller   1612] WAMPlet detected: clandeck.main
2014-04-20 17:44:37+0200 [Controller   1612] WAMPlet detected: clandeck.irc
2014-04-20 17:44:37+0200 [Controller   1612] Loading from local config 'c:\Temp\test1\.crossbar\config.json' ..
2014-04-20 17:44:37+0200 [Controller   1612] Worker PID 2668 process connected
2014-04-20 17:44:37+0200 [Worker 1     2668] Log opened.
2014-04-20 17:44:37+0200 [Worker 1     2668] Warning, could not set process title (setproctitle not installed)
2014-04-20 17:44:37+0200 [Worker 1     2668] Starting from node directory c:\Temp\test1\.crossbar.
2014-04-20 17:44:38+0200 [Worker 1     2668] Running on IOCPReactor reactor.
2014-04-20 17:44:38+0200 [Worker 1     2668] Entering event loop ..
2014-04-20 17:44:38+0200 [Controller   1612] Worker 2668: Started.
2014-04-20 17:44:38+0200 [Controller   1612] Worker 2668: CPU affinity is [0, 1, 2, 3, 4, 5, 6, 7]
2014-04-20 17:44:38+0200 [Controller   1612] Worker 2668: Router started (1)
2014-04-20 17:44:38+0200 [Controller   1612] Worker 2668: Realm started on router 1 (None)
2014-04-20 17:44:38+0200 [Controller   1612] Worker 2668: Transport web/tcp (1) started on router 1
2014-04-20 17:44:38+0200 [Controller   1612] Local configuration loaded.
2014-04-20 17:44:38+0200 [Controller   1612] WampWebSocketServerFactory starting on 9000
2014-04-20 17:44:38+0200 [Controller   1612] Starting factory <autobahn.twisted.websocket.WampWebSocketServerFactory instance at 0x03598918>
2014-04-20 17:44:38+0200 [Worker 1     2668] Site starting on 8080
2014-04-20 17:44:38+0200 [Worker 1     2668] Starting factory <twisted.web.server.Site instance at 0x0346C828>
...
```

Open `http://localhost:8080` in your browser. You should see a 404 page rendered by **Crossbar**.io.
