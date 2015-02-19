An ElasticLib node is a process which manages repositories on a given computer. 
It exposes an HTTP API but is also a client of this same HTTP API, in order to communicate with remote nodes.

## Running a node

In order to run a node, type:

```
$ <install_dir>/elasticlib/bin/elasticlibd <mode> [elasticlib_home]
```

Where:
* `<install_dir>` is the installation parent directory.
* `<mode>` can be any of:
  * `run` to execute the node in the foreground.
  * `start` to execute the node in the background.
  * `stop` to stop execution of a node running in the background.
* `[elasticlib_home]` is the node home directory. This parameter is optional and defaults to `<install_dir>/elasticlib/node/home`.

The same applies to Windows, except that you have to use the `elasticlibd.cmd` command instead of `elasticlibd`. Furthermore, to execute the node in the background, you have to install it as a Windows service. To this end, the following values are available for the `<mode>` parameter on Windows:
* `install` to install the node as a Windows service.
* `remove` to uninstall the already installed node Windows service.
* `manage` to launch the node Windows service admin panel. 



## The node home directory

Each node uses a dedicated home directory in order to store various things:
* Configuration
* Log files
* A Berkeley DB database



## Logging

ElasticLib uses the [Logback logging library](http://logback.qos.ch/).

Logging may be configured by editing the `logback.xml` file located in the node home directory.

The default node home directory already contains a `logback.xml` file with the following configuration:
* Logs are written in a rolling file located in the _logs_ folder under the node home directory.
* Additionally, if you run a node in the foreground, they are also redirected to the standard output.



## Configuration

Node configuration comes from two sources:
* Default configuration, which should be appropriate in most cases.
* The `config.yml` file located in the node home directory, which overloads the default configuration.

Note that actual configuration is outputted on logs at startup.

If you want to edit your `config.yml` file, all configuration properties follow:

### Node

Theses properties define how the node will publish itself to other nodes. They default to empty values,
meaning that corresponding values will be dynamically generated at runtime.

* `node.name` Node name. If empty, the node takes the name of its host.
* `node.uris` URI(s) this node will publish itself in the cluster so that remote nodes may connect to it. Generated at runtime if empty.

### HTTP

The node API is exposed over HTTP, with following settings:

* `http.host` Node bind host. Defaults to `0.0.0.0` (that is, any local address).
* `http.port` Node TCP port. Defaults to `9400`.
* `http.context` Node deployment context. Default to `/`.

### Discovery

The discovery module allows the node to find remotes without configuration.

#### Multicast

Multicast discovery is done by sending periodically IP multicast requests. All nodes configured to listen
to theses requests will respond to them.

* `discovery.multicast.listen` Whether listening to multicast discovery requests is enabled. 
If disabled, this node will not be discoverable by other ones.
* `discovery.multicast.ping.enabled` Whether discovery by multicast requests is enabled.
* `discovery.multicast.ping.interval` Multicast discovery requests interval. Please be warned that increasing this rate may cause major congestion on your network!
* `discovery.multicast.group` Multicast discovery group address. 
Valid multicast group addresses are in the range 224.0.0.0 to 239.255.255.255, inclusive (Class D IP addresses). 
The address 224.0.0.0 is reserved and should not be used.
* `discovery.multicast.port` Multicast discovery port.
* `discovery.multicast.ttl` Multicast discovery packets time to live. 
Must be in the range 0 to 255, inclusive. If TTL is set to 0, packets are only delivered locally.

#### Unicast

Unicast discovery is done by requesting a list of nodes to one or several predefined
gossip node(s).

* `discovery.unicast.enabled` Whether unicast discovery is enabled.
* `discovery.unicast.interval` Unicast discovery task scheduling interval.
* `discovery.unicast.uris` URI(s) of the remotes node to contact for unicast discovery. 
If empty, all known remotes are contacted.

### Remotes

This module periodically pings all known remotes to ensure they are up and reachable.

* `remotes.ping.enabled` Whether remote nodes ping is enabled.
* `remotes.ping.interval` Remote nodes ping task scheduling interval.
* `remotes.cleanup.enabled` Whether unreachable remote nodes are automatically removed.
* `remotes.cleanup.interval` Unreachable remote nodes cleanup task scheduling interval.

### Tasks

Periodic tasks settings.

* `tasks.poolSize` Tasks executor thread pool size.

### Staging

Staging allows resumable content upload. Corresponding settings follow:

* `staging.maxSize` Maximum number of suspended content staging sessions.
* `staging.timeout` Suspended content staging sessions timeout.
* `staging.cleanup.enabled` Whether suspended content staging sessions are periodically cleaned.
* `staging.cleanup.interval` Periodicity at which suspended content staging sessions cleanup is performed.

### Storage

Storage module misc settings.

* `storage.sync.enabled` Whether deffered databases are periodically flushed.
* `storage.sync.interval` Periodicity at which deffered databases are flushed.

### JE

Any valid Berkeley DB JE configuration can be added in the _config.yml_ file and
will be used to configure the database environnements used by:
* The node backend storage
* Each repository internal database

Please look at the [Berkeley DB Java Edition documentation](http://docs.oracle.com/cd/E17277_02/html/java/com/sleepycat/je/EnvironmentConfig.html) 
to see all valid configuration properties.

For instance, if you want to set the `je.lock.timeout` and `je.lock.nLockTables` properties, 
add the following in your configuration file:

```yaml
je:
  lock:
    timeout: 60 seconds
    nLockTables: 1
```

