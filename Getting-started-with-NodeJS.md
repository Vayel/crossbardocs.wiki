Install NodeJS and the Node package manager:

```shell
sudo apt-get install nodejs npm
```

Install AutobahnJS and dependencies (globally):

```shell
sudo npm install -g autobahn
```

```shell
export NODE_PATH=/usr/local/lib/node_modules
```
http://nodejs.org/api/modules.html#modules_loading_from_the_global_folders

Create a new application from template:

```shell
cd $HOME
crossbar init --template hello:nodejs --appdir cbnode1
```
