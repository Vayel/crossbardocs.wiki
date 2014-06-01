To create a new **Crossbar**.io node and generate a Python-based "Hello world!" example application:

```shell
crossbar init --template hello:python --appdir $HOME/cbtest_hello
```

Start your new **Crossbar**.io node using:

```shell
crossbar start --cbdir $HOME/cbtest_hello/.crossbar
```

Open [`http://localhost:8080/ws`](http://localhost:8080/ws) in your browser.

