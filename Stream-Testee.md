Crossbar.io includes a *testee* (pseudo) transport, which just echo's back anything at a stream level (TCP or Unix domain socket).

**This feature is for debugging, development and benchmarking purposes.**

Here is an example configuration:

```json
{
   "workers": [
      {
         "type": "router",
         "transports": [
            {
               "type": "stream.testee",
               "endpoint": {
                  "type": "tcp",
                  "port": 9000,
                  "backlog": 1024
               }
            }
         ]
      }
   ]
}
```

Now you can connect e.g. via telnet to the host on port 9000.

http://stackoverflow.com/a/1824817/884770
http://www.lenholgate.com/blog/2005/11/windows-tcpip-server-performance.html

```
oberstet@THINKPAD-T410S /c/Temp
$ ./EchoServerTest.exe -server 127.0.0.1 -port 9000 -connections 60000 -connectionBatchSize 1000 -connectionBatchDelay 600 -hold -pause
Creating 60000 connections
1000 connections created
2000 connections created
...
59000 connections created
60000 connections created
All connections in progress
All connections complete in 47545ms
60000 established. 0 failed.
Press return to close connections
```