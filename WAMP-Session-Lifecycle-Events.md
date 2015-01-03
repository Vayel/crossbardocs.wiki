

```python
from autobahn.asyncio.wamp import ApplicationSession, ApplicationRunner

class MyComponent(ApplicationSession):

   def onConnect(self):
      print("transport connected")
      self.join(self.config.realm)

   def onJoin(self, details):
      print("session joined")

   def onLeave(self, details):
      print("session left")

   def onDisconnect(self):
      print("transport disconnected")

if __name__ == '__main__':
   runner = ApplicationRunner(url = "ws://localhost:8080/ws", realm = "realm1")
   runner.run(MyComponent)
```

[Full image](./images/wamp_session_lifecycle1.png?raw=true)
![pkt-gen results](./images/wamp_session_lifecycle1.png?raw=true)

[Full image](./images/wamp_session_lifecycle2.png?raw=true)
![pkt-gen results](./images/wamp_session_lifecycle2.png?raw=true)
