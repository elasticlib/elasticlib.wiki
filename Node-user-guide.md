An ElasticLib node is a process which manages repositories on a given computer. 
It exposes an HTTP API but is also a client of this same HTTP API, in order to communicate with remote nodes.

## Running a node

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



## The node home directory

Each node uses a dedicated home directory in order to store various things:
* Configuration
* Log files
* A Berkeley DB database
