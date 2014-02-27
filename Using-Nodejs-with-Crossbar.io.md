Crossbar.io allows to integrate application components running inside Nodejs in a WAMP based system. Application components use AutobahnJS to connect to Crossbar.io - the same library and API that developers use to connect frontends running in browsers via WAMP.

The following is a step-by-step guide that shows how to run Nodejs-based application components in Crossbar.io connected system.

## Consuming a time service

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

## Providing a time service

### Disable Demo Component

Delete the following lines from `~/test1/.cbdata/config.json`

```javascript
"classes": [
    "crossbar.demo.TimeService"
]
```

### Backend Component

Create a test script `~/test1/timeservice.js`

```javascript
var autobahn = require('autobahn');

var connection = new autobahn.Connection({
   url: 'ws://127.0.0.1:9000/',
   realm: 'realm1'}
);

connection.onopen = function (session) {

   function utcnow() {
      console.log("Someone is calling me;)");
      now = new Date();
      return now.toISOString();
   }

   session.register('com.timeservice.now', utcnow).then(
      function (registration) {
         console.log("Procedure registered:", registration.id);
      },
      function (error) {
         console.log("Registration failed:", error);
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
nodejs timeservice.js
```

You should see output like this

```
oberstet@vbox-ubuntu1310:~/test1$ nodejs timeservice.js 
Procedure registered: 2943169627316209
```

Open a third terminal and run

```
nodejs gettime.js
```

You should see similar output as before, but this time the procedure called is running from our JavaScript timeservice component.


