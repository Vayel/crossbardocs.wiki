Here is how to build Python and Crossbar.io from sources.

## Python (Linux)

> Note: This recipe was tested on a completely fresh Ubuntu 14.04 LTS 64-bit server.

Update your system (recommended):

```shell
sudo apt-get update
sudo apt-get dist-upgrade
```

Install some build tools:

```shell
sudo apt-get install build-essential libssl-dev libffi-dev \
   libreadline-dev libbz2-dev libsqlite3-dev libncurses5-dev
```

Build Python from vanilla sources and install it to your home directory:

```shell
cd $HOME
wget https://www.python.org/ftp/python/2.7.7/Python-2.7.7.tar.xz
tar xvf Python-2.7.7.tar.xz
cd Python-2.7.7
./configure --prefix=$HOME/python277
make
make install
```

Install Pip:

```shell
wget https://bootstrap.pypa.io/get-pip.py
~/python277/bin/python get-pip.py
```

Install Crossbar:

```shell
~/python277/bin/pip install crossbar[tls,msgpack,manhole,system]
```

Run Crossbar:

```shell
~/python277/bin/crossbar version
```

## PyPy (Linux)

Install PyPy to your home directory:

```shell
cd $HOME
wget https://bitbucket.org/pypy/pypy/downloads/pypy-2.3-linux64.tar.bz2
tar xvjf pypy-2.3-linux64.tar.bz2
```

Install Pip:

```shell
wget https://bootstrap.pypa.io/get-pip.py
~/pypy-2.3-linux64/bin/pypy get-pip.py
```

Install Crossbar:

```shell
~/pypy-2.3-linux64/bin/pip install crossbar[tls,msgpack,manhole,system]
```

Run Crossbar:

```shell
~/pypy-2.3-linux64/bin/crossbar version
```


## Install Crossbar from Sources

```shell
cd $HOME
git clone git@github.com:crossbario/crossbar.git
cd crossbar/crossbar
git tag -l
git checkout v0.9.4
pip install -e .[tls,msgpack,manhole,system]
```

> Note: You should use the latest *tagged* version from the repo, *not* trunk.
