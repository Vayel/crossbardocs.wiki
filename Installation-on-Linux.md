## Prerequisites

You can run Crossbar under CPython or PyPy. PyPy is recommended, at least for production use, since it brings significant speed gains.

### Running under CPython

Update your system (optional, but recommended anyway):

```
sudo apt-get update
sudo apt-get dist-upgrade
```

On **Debian** based systems (such as Ubuntu), please install the following:

```console
sudo apt-get install build-essential libssl-dev libffi-dev python-dev
```

On **RedHat** based systems, please install the following:

```console
yum install libffi-devel -y
pip upgrade twisted
pip install ez_setup
pip install six
pip install pyopenssl
pip install pycrypto
pip install wsaccel
pip install ujson
pip upgrade distribute
```

### Running under PyPy

To install **Crossbar**.io together with [PyPy](http://pypy.org/) on Linux, follow this recipe.

> * **Crossbar**.io runs on [CPython](https://www.python.org/) as well. It'll just run much faster on PyPy.
> * Your Linux distribution might have a PyPy package also. However, those are often well behind the official vanilla PyPy release.
> * This recipe was tested on [Ubuntu Desktop](http://www.ubuntu.com/download/desktop) (13.10, 64 bit) and on [Amazon EC2 with Ubuntu Server](http://cloud-images.ubuntu.com/locator/ec2/) (13.10, 64 bit).

Update your system (optional, but recommended anyway):

```
sudo apt-get update
sudo apt-get dist-upgrade
```

> Note: `dist-upgrade` will NOT upgrade the distribution to a new major version (e.g. from 12.04 to 12.10). That would be done using `sudo do-release-upgrade`.

Install build dependencies (if you don't have those):

```
sudo apt-get install build-essential libssl-dev
```

Then install [PyPy](http://pypy.org/) and [pip](http://pip.readthedocs.org/en/latest/installing.html):

```
cd $HOME
wget https://bitbucket.org/pypy/pypy/downloads/pypy-2.4.0-linux64.tar.bz2
tar xvjf pypy-2.4.0-linux64.tar.bz2
export PATH=$HOME/pypy-2.4.0-linux64/bin:${PATH}
wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
pypy get-pip.py
```

To add PyPy permanently to your path:

```
echo 'export PATH=${HOME}/pypy-2.4.0-linux64/bin:${PATH}' >> ~/.profile
```
Finally, add a symbolic link to use PyPy instead the system Python:

```
cd pypy-2.4.0-linux64/bin
ln -s pypy python
```

## Crossbar.io

To install **Crossbar**.io with minimal (required) dependencies:

```console
pip install crossbar
```

To install **Crossbar**.io with all additional (optional) dependencies:

```console
pip install crossbar[tls,msgpack,manhole,system]
```

To check the installation:

```console
ubuntu@ip-10-229-126-122:~$ crossbar version

Crossbar.io software versions:

Crossbar.io     : 0.9.9
Autobahn        : 0.9.2
Twisted         : 14.0.2-EPollReactor
Python          : 2.7.8
UTF8 Validator  : autobahn
XOR Masker      : autobahn
```

To update an existing **Crossbar**.io installation:

```
pip install -U crossbar
```

## Next

Ready to go? Please follow the [First Steps](First Steps).
