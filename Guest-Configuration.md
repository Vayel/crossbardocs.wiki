Guest workers allow you to use Crossbar.io to start application components written in languages other than Python (the language which Crossbar.io is written in). This makes deployment of WAMP applications easier, since you can start an entire application backend just by starting Crossbar.io.

Guest workers are configured under `workers`, as type `guest`.

Here are a couple of example parts of a configuration:


```javascript
{
   "type": "guest",
   "executable": "usr/bin/node",
   "arguments": [
      "backend.js"
   ],
   "options": {
      "workdir": "../node",
      "watch": {
         "directories": ["../node"],
         "action": "restart"
      }
   }
}
```

```javascript
{
   "type": "guest",
   "executable": "java",
   "arguments": [
      "-classpath", "./target/classes:./target/dependency/*",
      "ws.wamp.jawampa.CrossbarExample",
      "ws://127.0.0.1:8080/ws", "realm1"
   ],
   "options": {
      "workdir": ".."
   }
}
```

## Path to the executable

The argument `executable` provides the path to the executable that Crossbar.io uses when starting the worker. 

Crossbar.io first parses this as an absolute path as well as a relative path (relative to the `workdir` in `options`). If no executable is found there, then it considers it an environment variable and attempts to use the path stored there.
