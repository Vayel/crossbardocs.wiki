To install **Crossbar**.io together with [PyPy](http://pypy.org/) on Linux, follow this recipe.

> This was tested on Ubuntu 13.10 desktop and on Amazon EC2 with Ubuntu 13.10 server, both 64 bit.

Update your system (optional, but recommended anyway):

```
sudo apt-get update
```

Install development tools (if you don't have those):

```
sudo apt-get install build-essential
sudo apt-get install libssl-dev
```

Then install [PyPy](http://pypy.org/) and [pip](http://pip.readthedocs.org/en/latest/installing.html):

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

