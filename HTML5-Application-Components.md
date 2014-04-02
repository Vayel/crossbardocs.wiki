Write me.

Create a new **Crossbar**.io node:

```shell
cd $HOME
mkdir test1
cd test1
crossbar init
```

Create a file `$HOME/test1/index.html`:

```html
<!DOCTYPE html>
<html>
   <body>
      <h1>PubSub</h1>
      <script>
         AUTOBAHN_DEBUG = true;
      </script>
      <script src="https://autobahn.s3.amazonaws.com/autobahnjs/latest/autobahn.min.jgz">
      </script>
      <script>
         var connection = new autobahn.Connection({
            url: 'ws://127.0.0.1:8080/ws',
            realm: 'realm1'}
         );

         connection.onopen = function (session) {

            console.log("session established!");

            function onevent1(args, kwargs) {
               console.log("got event:", args, kwargs);
            }

            // subscribe to receive events on a topic ..
            //
            session.subscribe('com.myapp.mytopic1', onevent1).then(
               function (subscription) {
                  console.log("ok, subscribed with ID " + subscription.id);
               },
               function (error) {
                  console.log(error);
               }
            ); 
         };

         connection.onclose = function (reason, details) {
            console.log("connection lost", reason);
         }

         connection.open();

         // button click handler .. will publish an event
         //
         function publish1() {
            if (connection.session) {
               // publish an event to a topic ..
               //
               connection.session.publish("com.myapp.mytopic1", ["Hello, world!"]);
               console.log("event published!");
            } else {
               console.log("cannot publish: no session");
            }
         }
      </script>
      <button onclick="publish1()">Publish</button>
   </body>
</html>
```