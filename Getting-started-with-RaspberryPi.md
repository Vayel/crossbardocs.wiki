http://www.raspberrypi.org/help/noobs-setup/
Raspbian

```console
pi@raspberrypi ~ $ uname -a
Linux raspberrypi 3.12.28+ #709 PREEMPT Mon Sep 8 15:28:00 BST 2014 armv6l GNU/Linux
pi@raspberrypi ~ $ which python
/usr/bin/python
pi@raspberrypi ~ $ python -V
Python 2.7.3
```

```
sudo apt-get update
sudo apt-get dist-upgrade
```

```
sudo apt-get install -y build-essential libssl-dev libffi-dev python-dev
```

wget https://bootstrap.pypa.io/get-pip.py

sudo python get-pip.py


pi@raspberrypi ~ $ which pip
/usr/local/bin/pip
pi@raspberrypi ~ $ pip -V
pip 1.5.6 from /usr/local/lib/python2.7/dist-packages (python 2.7)


sudo pip install crossbar[complete]


```console
pi@raspberrypi ~ $ which crossbar
/usr/local/bin/crossbar
pi@raspberrypi ~ $ time crossbar version

Crossbar.io package versions and platform information:

Crossbar.io     : 0.9.10
Autobahn        : 0.9.3
UTF8 Validator  : autobahn
XOR Masker      : autobahn
Twisted         : 14.0.2-EPollReactor
Python          : 2.7.3-CPython
OS              : Linux-3.12.28+-armv6l-with-debian-7.6
Machine         :


real    0m15.908s
user    0m15.470s
sys     0m0.240s
```

```console
pi@raspberrypi ~ $ sudo cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_cur_freq
1000000
```
