Crossbar.io includes a *testee* (pseudo) transport, which just echo's back anything at a stream level (TCP or Unix domain socket).

**This feature is for debugging, development and benchmarking purposes.**

Here is an example configuration:

```json
{
   "workers": [
      {
         "type": "router",
         "transports": [
            {
               "type": "stream.testee",
               "endpoint": {
                  "type": "tcp",
                  "port": 9000,
                  "backlog": 1024
               }
            }
         ]
      }
   ]
}
```