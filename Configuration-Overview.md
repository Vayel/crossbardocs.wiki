## Introduction

For example, here is the contents of a typical Crossbar.io node directory:

File | Description
---|---
**`./.crossbar/`** | **Crossbar.io node directory**
`./.crossbar/config.json` | Local node configuration
`./.crossbar/myapp.sock` | A Unix domain socket of a configured *Transport*
`./.crossbar/log` | Log directory
`./.crossbar/log/node.log` | Current log file
`./.crossbar/log/node.log.2014_4_26` | Archived log file
`./.crossbar/cookies.db` | Crossbar.io authentication cookie database
`./.crossbar/dhparam.pem` | TLS Diffie-Hellman server parameter file
`./.crossbar/myserver_key.pem` | TLS key of server
`./.crossbar/myserver_cert.pem` | TLS certificate of server

## Local Configuration

The local configuration of a **Crossbar**.io node is defined in a **[JSON](http://www.json.org/) file `.crossbar/config.json`** within the node directory.

> The default path of the configuration file can be overridden using the `--cbdir` and `--config` options of the **Crossbar**.io command line interface (CLI). See `crossbar start --help`.

A configuration has two sections for `controller` configuration and definition of `workers`

```javascript
{
   "controller": {
   },
   "workers": [
   ]
}
```

> Only *Worker* and *Guest* processes are listed in the configuration (not the node *Controller*).

You can check a configuration by doing:

```shell
oberstet@corei7ub1310:~/mynode1$ crossbar check
Checking local configuration file /home/oberstet/mynode1/.crossbar/config.json
Checking process item 1 ..
Checking process item 2 ..
Checking process item 3 ..
Checking module item 1 ..
Checking realm item 1 ('realm1') ..
Checking transport item 1 ..
Ok, configuration file looks good.
```

> `crossbar check` will do quite some checks to see if there are any syntactical issues, e.g. invalid attributes. It will NOT catch all possible configuration issues. E.g. if you configure 2 router transports listening on the *same* TCP port, that won't work. In this case, you will only get error feedback upon starting the node.

## Where to go

1. [[Controller Configuration|Controller Configuration]]
2. [[Router Configuration|Router Configuration]]
3. [[Container Configuration|Container Configuration]]
4. [[Guest Configuration|Guest Configuration]]
