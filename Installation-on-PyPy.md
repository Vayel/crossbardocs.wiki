To install **Crossbar**.io together with [PyPy](http://pypy.org/) on Linux:

```
cd $HOME
wget https://bitbucket.org/pypy/pypy/downloads/pypy-2.2.1-linux64.tar.bz2
tar xvjf pypy-2.2.1-linux64.tar.bz2
export PATH=$HOME/pypy-2.2.1-linux64/bin:${PATH}
wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
pypy get-pip.py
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



