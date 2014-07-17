## Programmatic Use

The reflection services of Crossbar.io are exposed via two procedures

 * `wamp.reflect.describe`
 * `wamp.reflect.define`

and two topics

 * `wamp.reflect.on_define`
 * `wamp.reflect.on_undefine`


### wamp.reflect.describe

```javascript
{
   "$schema": "http://wamp.ws/schema#",
   "uri": "wamp.reflect.describe",
   "type": "procedure",
   "title": "Describe URI",
   "description": "Describe WAMP procedures, topics and errors. \
      The procedure takes an optional URI argument to only query \
      a single URIs declaration."
   "args": {
      "type": "array",
      "items": [
         {
            "type": "string",
            "title": "uri",
            "description": "When provided, restrict query to this URI, \
               otherwise return schema information for all URIs."
         }
      ]
   }
}
```
