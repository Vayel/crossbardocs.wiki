For running **Crossbar**.io in production, you might want to:

* automatically start **Crossbar**.io at system boot as a daemon (background service) and under a dedicated service user (non-root)
* automatically restart **Crossbar**.io if it exits (either deliberately, or by accident)

There are different approaches and tools to accomplish above.

The following describes how to monitor and restart **Crossbar**.io automatically using [Daemontools](http://cr.yp.to/daemontools.html).

**Daemontools** is a simple, effective, highly secure tool create by [Dan Bernstein](http://en.wikipedia.org/wiki/Daniel_J._Bernstein) (aka "djb").

## Installation

```
sudo apt-get install daemontools
sudo apt-get install daemontools-run
```

```
sudo mkdir /etc/service/crossbar
```

```
sudo vi /etc/service/crossbar/run
```

```
#!/bin/sh

exec /usr/bin/setuidgid ubuntu \
   /home/ubuntu/pypy-2.2.1-linux64/bin/crossbar start \
   --cbdir /home/ubuntu/cbdemo/.crossbar \
   --logdir /home/ubuntu/cbdemo/.crossbar/log
```

```
sudo chmod +x /etc/service/crossbar/run
```

```
sudo apt-get install csh
```

```
sudo vi /etc/rc.local
```

```
/bin/csh -cf '/usr/bin/svscanboot &'

exit 0
```

```
sudo svstat /etc/service/crossbar/
```

## Logging



```
sudo mkdir /etc/service/crossbar/log
```

```
sudo vi /etc/service/crossbar/log/run
```

```
#!/bin/sh

mkdir -p /home/ubuntu/cbdemo/.crossbar/log
chown -R ubuntu:ubuntu /home/ubuntu/cbdemo/.crossbar/log
exec 2>&1
exec /usr/bin/setuidgid ubuntu /usr/bin/multilog t s10485760 n5 '!tai64nlocal' /home/ubuntu/cbdemo/.crossbar/log
```

```
sudo chmod +x /etc/service/crossbar/log/run
```

```
ubuntu@ip-10-229-126-122:~$ sudo svstat /etc/service/crossbar /etc/service/crossbar/log/
/etc/service/crossbar: up (pid 1016) 170 seconds
/etc/service/crossbar/log/: up (pid 1014) 170 seconds
```