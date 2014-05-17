Crossbar.io **Worker** and **Guest** process enviroments can be tuned via configuration.

Here is an example Guest process:


```javascript
{
   "processes": [
      {
         "type": "guest",
         "executable": "/usr/bin/env",
         "stdout": "log",
         "options": {
            "env": {
               "inherit": false,
               "vars": {
                  "AWESOME": "sure"
               }
            }
         }
      }
   ]
}
```

`options.env` allows you to control the environment that the process will run under.

If `options.env.inherit` is a `bool`, the value determines whether the parent's (Crossbar.io node controller) environment will be inherited by the guest/worker.

If `options.env.inherit` is a `list`, the values in the list specify the environment variables from the parent's environment that will be inherited:

```javascript
{
   "processes": [
      {
         "type": "guest",
         "executable": "/usr/bin/env",
         "stdout": "log",
         "options": {
            "env": {
               "inherit": ["HOME", "JAVA_HOME"],
               "vars": {
                  "AWESOME": "sure"
               }
            }
         }
      }
   ]
}
```

Finally, `options.env.vars` allows you to provide a dictionary (of string-value keys and values) that provide (an additional) list of enviroment variables to set.

> Please note that on Windows, certain restrictions apply due to [this](http://twistedmatrix.com/trac/ticket/1640). In particular, you cannot empty the enviroment of a guest/worker by setting `inherit == false`.
