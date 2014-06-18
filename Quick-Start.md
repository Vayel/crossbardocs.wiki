**Step 1: Install Crossbar.io**

Get [Python](http://python.org) and install **Crossbar**.io with required dependencies

```shell
pip install crossbar
```
> To install *all optional parts* as well, do `pip install crossbar[tls,msgpack,manhole,system]`

**Step 2: Create an App**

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

**Step 3: Run the App**

Start the **Crossbar**.io node

```shell
cd hello
crossbar start
```

and open [`http://localhost:8080/`](http://localhost:8080/) in your browser.
