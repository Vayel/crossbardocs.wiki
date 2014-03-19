**Crossbar**.io has best-in-class compliance to the WebSocket protocol (RFC6455).

This is testified via the [**Autobahn**|Testsuite](http://autobahn.ws/testsuite/), the [industry standard](http://autobahn.ws/testsuite/#users) WebSocket compliance testsuite which includes more than 500 automated test cases. In the end, we should know, since we created **Autobahn**|Testsuite;)

Protocol compliance is important for mainly two reasons:
* interoperability
* security

You don't want an evil client disturb or break your servers, or fail to serve clients because of interoperability issues.

**Check out the compliance reports [here](http://crossbar.io/download/reports/20140319/index.html).**

## Testing yourself

Install the testsuite:

```
pip install -U autobahntestsuite
```

Create a **Crossbar**.io node with a testee configuration

```
cd $HOME
mkdir test
cd test
crossbar init --template testee
```

This will create a configuration with a **testee transport**:

```javascript
"transports": [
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
]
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

Testing will take some time. It runs over 500 test cases. In the end, it'll leave HTML report files:

```
oberstet@COREI7 /c/Temp
$ ls -la reports/servers/ | wc -l
   1047
oberstet@COREI7 /c/Temp
$ ls -la reports/servers/index.html
-rw-r--r--    1 oberstet Administ   452867 Mar 19 11:02 reports/servers/index.html
```
