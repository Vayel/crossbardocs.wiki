# Prerequisites

Install [NodeJS](http://nodejs.org/) and the [Node package manager](https://www.npmjs.org/):

```shell
sudo apt-get install nodejs npm
```

Install [AutobahnJS](https://github.com/tavendo/AutobahnJS/) [from NPM](https://www.npmjs.org/package/autobahn) and dependencies (globally):

```shell
sudo npm install -g autobahn
```

Add the following to your `.profile` (see [here](http://nodejs.org/api/modules.html#modules_loading_from_the_global_folders)):

```shell
export NODE_PATH=/usr/local/lib/node_modules
```

# Create an app

To create a new **Crossbar**.io node and generate a [JavaScript](http://en.wikipedia.org/wiki/JavaScript) / [AutobahnJS](https://github.com/tavendo/AutobahnJS) based "Hello world!" example application:

```shell
crossbar init --template hello:nodejs--appdir $HOME/hello
```

This will initialize a new node and application under `$HOME/hello` using the application template `hello:nodejs`.

> To get a list of available templates, use `crossbar templates`.

You should see the application template being initialized: