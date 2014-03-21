A **Crossbar**.io configuration defines a list of **Node Processes**

```javascript
{
   "processes": [
   ...
   ]
}
```

Each **Node Process** must have a `type` defined, may contain `options` and usually will have `type` specific attributes.

E.g. here is part of a **Router Process** configuration

```javascript
{
   "processes": [
      {
         "type": "router",
         "options": {
            "pythonpath": [".."],
            "cpu_affinity": [3]
         },
         "realms": [...],
         "transports": [...],
         "links": [...]
      }
   ]
}
```

The following process types are defined:

1. **`"router"`**
2. **`"component.python"`**
3. **`"component.program"`**
3. **`"adapter.postgres"`** *(planned)*
3. **`"adapter.oracle"`** *(planned)*
3. **`"adapter.rest"`** *(planned)*
3. **`"adapter.srdp"`** *(planned)*
