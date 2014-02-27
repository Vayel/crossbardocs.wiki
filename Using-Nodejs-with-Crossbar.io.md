## Run a component

### Prepare

Create project directory

```
mkdir ~/test1
cd ~/test1
```

and initialize a new Crossbar.io node

```
crossbar init
```

> This will create a demo configuration which will start two demo application components in the node.
   
Install Nodejs

```
sudo apt-get install nodejs npm
```

and AutobahnJS

```
npm install autobahn
```

### Demo script

Create a test script `~/test1/gettime.js`

```javascript
var autobahn = require('autobahn');

var connection = new autobahn.Connection({
   url: 'ws://127.0.0.1:9000/',
   realm: 'realm1'}
);

connection.onopen = function (session) {

   session.call('com.timeservice.now').then(
      function (now) {
         console.log("Current time:", now);
         connection.close();
      },
      function (error) {
         console.log("Call failed:", error);
         connection.close();
      }
   );
};

connection.open();
```

### Run demo

Start Crossbar.io in a first terminal

```
crossbar start
```

and run the script in a second terminal

```
nodejs gettime.js
```

You should see output like this

```
oberstet@vbox-ubuntu1310:~/test1$ nodejs gettime.js 
Current time: 2014-02-27T11:43:23Z
```
