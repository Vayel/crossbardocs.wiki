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

1. **`"router"`**, see [[Router Configuration|Router Configuration]]
2. **`"component.python"`**, see [[Python Component Configuration]]
3. **`"component.program"`**, see [[Program Component Configuration]]
4. **`"adapter.postgres"`** *(planned)*
5. **`"adapter.oracle"`** *(planned)*
6. **`"adapter.rest"`** *(planned)*
7. **`"adapter.srdp"`** *(planned)*
