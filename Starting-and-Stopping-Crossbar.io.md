When Crossbar.io forms part of your application, there are three approaches of starting Crossbar.io:

1. Start Crossbar.io from within your application
2. Start you application from Crossbar.io
3. Start Crossbar.io externally

# 1. Starting Crossbar.io from within your application

To start a Crossbar.io node from within your application, simply run the Crossbar.io executable using the usual language specific facilities.

E.g in Python, you can start Crossbar.io

```python
import subprocess
p = subprocess.Popen(["/home/oberstet/python278/bin/crossbar",
   "start", "--cbdir", "/home/oberstet/node1/.crossbar"])
```

> Note that you need to specifiy fully qualified paths here.

To stop Crossbar.io

```python
p.terminate()
p.wait()
```
