Write me.


```python
import datetime
from autobahn.twisted.wamp import ApplicationSession


class TimeService(ApplicationSession):

   def onConnect(self):
      self.join("realm1")

   def onJoin(self, details):

      def utcnow():
         now = datetime.datetime.utcnow()
         return now.strftime("%Y-%m-%dT%H:%M:%SZ")

      self.register(utcnow, 'com.timeservice.now')
```