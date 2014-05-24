Here is how to install Crossbar.io from sources.

## Install PyPy (optional)

```shell
cd $HOME
wget https://bitbucket.org/pypy/pypy/downloads/pypy-2.3-linux64.tar.bz2
tar xvjf pypy-2.3-linux64.tar.bz2
wget https://bootstrap.pypa.io/get-pip.py
~/pypy-2.3-linux64/bin/pypy get-pip.py
```

## Install Crossbar

```shell
cd $HOME
git clone git@github.com:crossbario/crossbar.git
cd crossbar
git tag -l
git checkout v0.9.4
~/pypy-2.3-linux64/bin/pip install -e .[tls,msgpack,manhole,system]
```

> Note: You should use the latest *tagged* version from the repo, *not* trunk.
