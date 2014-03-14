Create a **Crossbar**.io node with a testee configuration

```
cd $HOME
mkdir test
cd test
crossbar init --template testee
```

This will create a configuration with a **testee transport**:

```javascript
{
   "type": "websocket.testee",
   "endpoint": {
      "type": "tcp",
      "port": 9001
   },
   "url": "ws://localhost:9001",
   "options": {
      "compression": {
         "deflate": {
         }
      }
   }
}
```

Create a file `fuzzingclient.json`:

```javascript
{
   "servers": [
                  {
                     "url": "ws://127.0.0.1:9001"
                  }
               ],

   "cases": ["*"],
   "exclude-cases": [],
   "exclude-agent-cases": {}
}
```

Start **Crossbar**.io in a first terminal:

```
crossbar start
```

Start the testsuite in a second terminal:

```
wstest -m fuzzingclient -s fuzzingclient.json
```