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

exec /usr/bin/setuidgid ubuntu /home/ubuntu/pypy-2.2.1-linux64/bin/crossbar start --cbdir /home/ubuntu/cbdemo/.crossbar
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
