The console lets you access a node throught the command line. It can be started with the following command:

```
$ [INSTALL_DIR]/elasticlib/bin/elasticlib
```

where `[INSTALL_DIR]` is the Elasticlib installation parent directory. Please note that you certainly want to add the `[INSTALL_DIR]/elasticlib/bin/` directory to your `PATH`.



## Syntax

The general syntax is:

```
$ command arg0 arg1   'arg with space'
```

* Arguments are separated by spaces. Any argument that contains itself a space must be single-quoted.
* Commands are lower-cased. They may contain a white space as the `create repository` command. In that latter case, the command name has not to be quoted.
* Press the return key to execute the command.



## Getting help

If you ever feel lost, the `help` command lists all available commands. In order to display more information about a given command, type:

```
$ help '[COMMAND_NAME]'
```

where `[COMMAND_NAME]` is the name of the command you are looking help for. Quotes may be omitted if the name of this command does not contain any space.



## Miscellaneous features

* Commands and most parameters may be autocompleted by typing the tab key.
* Commands history is accessible with the up and down arrow keys.
* An OS specific command may be executed by prefixing it with an exclamation mark.
* Ctrl+C exits the console and Ctrl+L clears the screen.
* Built-in versions of the `ls`, `cd` and `pwd` commands are provided.



## Connecting to a node

Most commands run against a node. Therefore, when you start the console, you should first connect to a node.
To this end, use the `connect` command. Some examples:

_Connect to a node running on localhost on the default port._
```
$ connect http://localhost:9400
```

_Connect to a node running on your LAN._
```
$ connect http://192.168.1.10:9400
```

Autocomplete may help you to find the node URI, but please note that since it is based on multicast discovery,
which is unreliable, it could yield no result even if a node is up and reachable.

Once connected, you may also:
* Disconnect using the `disconnect` command.
* Display informations on the node using the `node` command.



## Managing repositories

in order to manipulate files, you should first create a repository. Each repository resides in a folder.
For instance, if you want to create a repository named _repo_ in you home directory,
connect to a node running on localhost and type:

```
$ create repository ~/repo
```

The repository root folder (here _repo_) must not exist or be empty at creation time. A repository may be
created anywhere on the filesystem, as long as you are connected to a node running on localhost. Note that
nothing prevents you from creating a repository when you are connected on a node running on another
computer, but this repository will be created on the remote computer filesystem, which may be confusing.

You can list repositories of the node you are currently connected at with the `repositories` command. 
Once you have created your repository, it should returns something like this:

```
$ repositories 
name: repo
guid: 58a55286b1d7f6835b2f396b64611259
path: /home/user/repo
open: true
    ...
```

A repository may be opened and closed with the `open` and `close` commands. By default, a repository
is always open. Once closed, all replications from or to this repository are stopped and you will
no longer be able to carry any operation on this repository.

You may also detach a repository from its current node with the `remove repository` command. Once
detached, you can move its folder to another place and attach it latter to another node with
`add repository` command.

A repository may also be physically deleted with the `drop repository` command. Please note that
once dropped, a repository can not be recovered!

An existing repository may be identified by its name, which corresponds to his root directory, or
his GUID, which is a randomly generated unique identifier. When you create or add a repository, you should provide the path to its root folder instead.

Some examples:

_Close and open the repository. In the first case, the repository is identified by its name,
in the second by its GUID._
```
$ close repo
ok
$ open 58a55286b1d7f6835b2f396b64611259
ok
```

_Detach this repository, move it elsewhere on the filesystem, and re-attach it._
```
$ remove repository repo
ok
$ !mv /home/use/repo /opt/repository
$ add repository /opt/repository/repo
ok
```
