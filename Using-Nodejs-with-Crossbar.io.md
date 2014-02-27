1. Create project directory

```
mkdir ~/test1
cd ~/test1
```

2. Initialize a new Crossbar.io node

```
crossbar init
```

> This will create a demo configuration which will start two demo application components in the node.
   
3. Install Nodejs

```
sudo apt-get install nodejs npm
```
4. Install AutobahnJS

```
npm install autobahn
```

5. Create a test script `~/test1/gettime.js`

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

6. Start Crossbar.io in a first terminal

```
crossbar start
```

7. And run the script in a second terminal

```
nodejs gettime.js
```
