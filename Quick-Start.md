## Install Crossbar.io

Get [Python 2](http://python.org) and install **Crossbar**.io with required dependencies

```shell
pip install crossbar
```
> To install *all optional parts* of Crossbar.io as well, do `pip install crossbar[tls,msgpack,manhole,system]`. If you run into issues with installation you might check out [here](/#installation).

## Create an App

Create a **Hello world!** application with a **HTML5/JavaScript frontend** and **Python backend**:

```shell
crossbar init --template hello:python --appdir hello
```
**OR**

Create a **Hello world!** application with a **HTML5/JavaScript frontend** and **NodeJS backend**:

```shell
crossbar init --template hello:nodejs --appdir hello
```

> You will need to install AutobahnJS for Node by doing `npm install -g autobahn` and have `NODE_PATH` set so Node finds it.

## Run the App

Start the **Crossbar**.io node

```shell
cd hello
crossbar start
```

and open [`http://localhost:8080/`](http://localhost:8080/) in your browser.
