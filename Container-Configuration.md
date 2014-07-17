**Python Components** are worker processes spawned by **Crossbar**.io which *directly* host application classes written in Python deriving from `autobahn.twisted.wamp.ApplicationSession`.

This relieves the application programmer from any boilerplate code for hooking up application components into **Crossbar**.io via WAMP.

For example, here is a **Python Component** configuration that will load the application class `timeservice.TimeService` in a worker process, connecting to the specified router:

```javascript
{
   "type": "component.python",
   "class": "timeservice.TimeService",
   "router": {
      "type": "websocket",
      "endpoint": {
         "type": "tcp",
         "host": "localhost",
         "port": 8080
      },
      "url": "ws://localhost:8080/ws",
      "realm": "realm1"
   },
   "options": {
      "pythonpath": [".."]
   }
}
```

The Python component has a couple of parameters:

1. `type`: must be `"component.python"` (*required*)
2. `class`: the Python WAMP application class, a module/classname of a class derived from `autobahn.twisted.wamp.ApplicationSession` (*required*)
3. `router`: the router to connect to - see below (*required*)
4. `options`: an optional dictionary for additional process wide configuration:

Option ]( Description
----](----
**`pythonpath`** ]( optional list of paths to add to PYTHONPATH module search path, e.g. `".."` (relative to node directory) or `"/home/joe/myapp/"`
**`cpu_affinity`** ]( optional list of CPU IDs to set process affinity to, e.g. `[1, 2]`
