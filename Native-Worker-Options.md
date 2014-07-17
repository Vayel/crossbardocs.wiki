Naitve Workers, that is *Routers* and *Containers* can be further configured with `options`.

The available `options` for native workers are:

option ]( description
---](---
**`title`** ]( The worker process title (default: **"crossbar-worker [router]"** or **"crossbar-worker [container]"**)
**`python`** ]( The Python executable to run the Worker with, e.g. `/opt/python27/bin/python` - this **must** be an absolute path (default: **same as controller**)
**`pythonpath`** ]( A list of paths to prepend to the Python seach path, e.g. `["..", "/home/joe/mystuff"]` (default: **[]**)
**`cpu_affinity`** ]( The worker CPU affinity to set - a list of CPU IDs (integers), e.g. `[0, 1]` (default: **unset**)
