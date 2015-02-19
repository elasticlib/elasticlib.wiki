The console lets you access a node throught the command line. It can be started with the following command:

```
$ <install_dir>/elasticlib/bin/elasticlib
```

where `<install_dir>` is the Elasticlib installation parent directory. Please note that you certainly want to add the `<install_dir>/elasticlib/bin/` directory to your `PATH`.

The same applies to Windows, except that you have to use the `elasticlib.cmd` command instead of `elasticlib`.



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
$ help <command>
```

where `<command>` is the name of the command you are looking help for. The command name has to be quoted if it contains any space.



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
$ create repository /home/user/repo
```

The repository root folder (here _repo_) must not exist or be empty at creation time. A repository may be
created anywhere on the filesystem, as long as you are connected to a node running on localhost. Note that
nothing prevents you from creating a repository when you are connected on a node running on another
computer, but this repository will be created on the remote computer filesystem, which may be confusing.

You can list repositories of the node you are currently connected at with the `repositories` command. 
Once you have created your repository, it should returns something like this:

```yaml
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



## Selecting a repository

Once you've got a repository, it's time to populate it. Files stored in a repository
are called contents. We are going to see in this section how to import contents,
update associated metadata and retrieve them.

All operations on contents are relative to a repository. Therefore, the first thing
to do is to select the repository to use with the `use` command. For instance, type
the following to select the repository we have previously created:

```
$ use repo
```

In the other hand, use the `leave` command to stop using the repository
you have previously selected.



## Importing contents

In order to import contents in a repository, use the `put` command. Its single parameter
is a path. If the path points to a file, a new content is created in the repository from
this file. If it points to a folder, a new content is created from each file in this 
folder and its sub-folders. Let's see some examples:

_Import a PDF file called test.pdf_

```yaml
$ put test.pdf
operation: create
content: 2dbc2b4893c28963f181cc28839ab9951f5fc769
revision: 60cd476e4068863c450dd33afbe5ad5800b9e6ac
```

_Import a folder called dir_

```yaml
$ put dir
Processing: dir/first.pdf
operation: create
content: 8ccac60d70f078887d34248fca9ce71995de5129
revision: 6f6a11072dbb0b0f9c89ca932488e977dc4a78d2

Processing: dir/aSubDir/second.png
operation: create
content: 46fcbf2b73ec92600168b65f256712342bb3b45b
revision: 1fb842e1c7d90f01a234a2268d34664b7d257cd1

Processing: dir/aSubDir/third.mp3
operation: create
content: 10675883f078d449beafb3e11e2da94705e2f89b
revision: 0a27f4fecc884b56e08cc20fe14a75086e422d3c
```

For each file imported, the following happens:

* A SHA-1 cryptographic hash of the content of the file is computed.
It creates a long number that (in practice) uniquely identifies the file.
You can see this hash on the previous example as the _content_ property of
the result of the command. It is used as the identifier of the content in
the repository.

* If a content with this hash is already stored in the repository, the process
stops there, indicating that the content is already stored. Otherwise metadata is 
automatically extracted from the file.

* The content of the file is then uploaded to the repository along with extracted
metadata.



## Updating metadata

A content in the repository never changes (but it can be deleted, as we will
see latter). In contrast, metadata associated with each content is versioned.
When you import a content, a snapshot of associated metadata is stored along.
Using the `update` command, you can modify this metadata. It will creates a second
revision. Each metadata revision is stamped with a SHA-1, as you can see in previous
examples with the _revision_ property.

The `update` command loads the current revision in an editor of your choice. For this
to be done, you have to define which editor to use in the console configuration. We will
see latter all configuration related things, for the moment please type:

```
$ set editor <editor>
```

Where you have to replace `<editor>` with your favorite editor.
Some possibilities that are expected to work properly on Linux:

* `'gedit -sw'`
* `'gvim -f'`
* `emacs`
* `kate`
* `kwrite`

And for Windows users:

* `notepad.exe`
* `'C:\Program Files (x86)\Notepad++\notepad++.exe -multiInst -notabbar -nossesion -noPlugin'`

Now, let's say you want to add a description to the previously imported _test.pdf_ file:

```
$ update 2dbc2b4893c28963f181cc28839ab9951f5fc769
```

If you have properly configured your editor, it should open with the current metadata
revision in YAML format. Edit this file in order to get something like:

```yaml
contentType: application/pdf
fileName: test.pdf
description: This is a test
```

Save and close the editor. If the operation succeeds, you should see a result similar
to:

```yaml
operation: update
content: 2dbc2b4893c28963f181cc28839ab9951f5fc769
revision: f747f29897e2be78956b4e127c9fdee0a72e94a0
```


## Downloading contents

Use the `get` command to download a content:

```
$ get 2dbc2b4893c28963f181cc28839ab9951f5fc769
```

The above command will download the _test.pdf_ content in your current working directory.



## Reviewing metadata

Use the `head` command to see the latest metadata revision of a given content:

```yaml
$ head 2dbc2b4893c28963f181cc28839ab9951f5fc769
content: 2dbc2b4893c28963f181cc28839ab9951f5fc769
length: 2,8 Mo (2960478 octets)
revision: f747f29897e2be78956b4e127c9fdee0a72e94a0
parent: 60cd476e4068863c450dd33afbe5ad5800b9e6ac
metadata:
  contentType: application/pdf
  description: This is a test
  fileName: test.pdf
```

The `revisions` command lists all revisions of a given content:

```yaml
$ revisions fa1a2a903f02a66b633fb798f03ed583d20eeea0 
content: 2dbc2b4893c28963f181cc28839ab9951f5fc769
length: 2,8 Mo (2960478 octets)
revisions:
- revision: f747f29897e2be78956b4e127c9fdee0a72e94a0
  parent: 60cd476e4068863c450dd33afbe5ad5800b9e6ac
  metadata:
    contentType: application/pdf
    description: This is a test
    fileName: test.pdf
- revision: 60cd476e4068863c450dd33afbe5ad5800b9e6ac
  metadata:
    contentType: application/pdf
    fileName: test.pdf
```



## Finding contents

Use the `find` command to search contents. it takes a Lucene seach query as parameter.
Some examples:

_If you don't explicitely specify a field, the search is done on the content itself:_
```yaml
$ find test
content: 2dbc2b4893c28963f181cc28839ab9951f5fc769
length: 2,8 Mo (2960478 octets)
revision: f747f29897e2be78956b4e127c9fdee0a72e94a0
parent: 60cd476e4068863c450dd33afbe5ad5800b9e6ac
metadata:
  contentType: application/pdf
  description: This is a test
  fileName: test.pdf
```

_Find contents which file name starts with 'test':_
```
$ find fileName:test*
```

_Find PDF contents:_
```
$ find contentType:"application/pdf"
```

You can learn more about Lucene queries syntax on [the Lucene official documentation](http://lucene.apache.org/core/4_10_3/queryparser/org/apache/lucene/queryparser/classic/package-summary.html#package_description).



## Deleting contents

Let's say you no longer want to keep the previously imported _test.pdf_ content. Use the
`delete` command:

```yaml
$ delete 2dbc2b4893c28963f181cc28839ab9951f5fc769
operation: delete
content: 2dbc2b4893c28963f181cc28839ab9951f5fc769
revision: 876319457eb0927872d7740e0fb4089b1443916f
```


## The repository history

All operations done a on repository can be rewieved using the `history` command.
Here it may display something like this:

```yaml
$ history
seq: 3
content: 2dbc2b4893c28963f181cc28839ab9951f5fc769
revision: 876319457eb0927872d7740e0fb4089b1443916f
timestamp: 23 janvier 2015 00:01:50 CET
operation: delete

seq: 2
content: 2dbc2b4893c28963f181cc28839ab9951f5fc769
revision: f747f29897e2be78956b4e127c9fdee0a72e94a0
timestamp: 23 janvier 2015 00:01:33 CET
operation: update

seq: 1
content: 2dbc2b4893c28963f181cc28839ab9951f5fc769
revision: 60cd476e4068863c450dd33afbe5ad5800b9e6ac
timestamp: 23 janvier 2015 00:00:23 CET
operation: create
```

Each issued command is recorded with:

* A sequence number, which serves as an identifier.
* Associated content and metadata revision SHA-1.
* The type of associated operation (a content creation, deletion or metadata update).
* A timestamp.



## Managing replications

Replications enable you to synchronize your repositories. In order to demonstrate this,
let's create another repository called _backup_:

```
$ create repository /home/user/backup
ok
```

Use the `create replication` command to create a replication. Its first argument is the
source repository and its second one is the destination repository:

```
$ create replication repo backup
ok
```

Replications are:
* Asynchronous: the above command returns immediately, but the replication occurs in the background afterwards.
* Continuous: once the replication is set up, any past or future operation on the source repository
is replicated on the destination repository.
* One-way: If you want to set up a two-way synchronization, create another replication from the destination
repository to the source one.

The status of all replications of a given node can be displayed using the `replications` command:

```yaml
$ replications 
source:
  name: repo
  guid: 58a55286b1d7f6835b2f396b64611259
  path: /home/user/test
destination:
  name: backup
  guid: 0207866955994d5b3bedd03df2b41a3b
  path: /home/user/backup
started: true
agent:
  curSeq: 4
  maxSeq: 4
  state: waiting
```

As you can guess from the above example, replications can be temporary paused. A stopped replication 
keeps its state, but no longer replicates operations. The following stops and restarts our replication:

```
$ stop test backup 
ok
$ start test backup 
ok
```

In the above example, the _agent_ property displays information about the agent which actually performs
the replication. With each started replication is associated an agent which reads the source repository
history and copies operations based on this history. The _maxSeq_ is the maximum event sequence number of
the history and the _curSeq_ is the sequence number of the currently processed event.

Replications can be deleted using the `drop replication` command:

```
$ drop replication test backup
```

This does not undo replicated operations, but no future operation will be replicated and the state of
the replication is deleted.



## Resolving conflicts

Replications can lead to conflictual changes to be shared between repositories. Let's say you have
imported the same content on source and destination repositories. You then update this content on both
repositories, but with a different change on the same metadata property. Set up a replication between 
these repositories for the conflict to happen.

If there is a conflict on a given content, the `head` command will display the two conflicting 
metadata revisions. You can resolve the conflict by updating the content. 
Both revisions will be prompted in the editor:

```yaml
#revision f747f29897e2be78956b4e127c9fdee0a72e94a0
contentType: application/pdf
description: This is a test
fileName: test.pdf

#revision 6cf64e08ea75de86dd23e27709d8ff083700024a
contentType: application/pdf
description: Another change
fileName: test.pdf
```

Edit the file, save and close the editor in order to resolve the conflict:

```yaml
contentType: application/pdf
description: Merged change
fileName: test.pdf
```

The full revision tree can be displayed using the `tree` command:

```
$ tree 2dbc2b4893c28963f181cc28839ab9951f5fc769 
*    revision: f9d6b7acccc54cb1ce14a23791c907d23fc53f12
|\   metadata:
| |    contentType: application/pdf
| |    description: Merged change
| |    fileName: test.pdf
| |
| *  revision: 6cf64e08ea75de86dd23e27709d8ff083700024a
| |  metadata:
| |    contentType: application/pdf
| |    description: Another change
| |    fileName: test.pdf
| |
* |  revision: f747f29897e2be78956b4e127c9fdee0a72e94a0
| |  metadata:
| |    contentType: application/pdf
| |    description: This is a test
| |    fileName: test.pdf
| |
|/
*  revision: 60cd476e4068863c450dd33afbe5ad5800b9e6ac
   metadata:
     contentType: application/pdf
     fileName: test.pdf
```



## Configuration

Configuration allows you to tweak various behaviours of the console.
Current console configuration can be displayed using the `config` command:

```yaml
$ config
default:
  node: ''
  repository: ''
discovery:
  enabled: true
  group: 235.141.20.10
  port: 23875
  ttl: 3
  pingInterval: 60 seconds
display:
  format: yaml
  color: true
  pretty: true
  progress: true
  http: false
editor: ''
```

Each configuration property has a default value which can be overloaded on a per-user basis.
The previous example shows all default values.

In order to change the value of a given property, use the `set` command:

```
$ set discovery.enabled false
ok
```

A property value can also be reset to its default value with the `unset` command,
and all properties values can be reset using the `reset` command.

Let's see the various configuration properties:

### Default

Theses properties allow you to specify a node and a repository to automatically connect to at console startup.

* `default.node` is the URI of the node to automatically connect to at console startup. Ignored if empty.
* `default.repository` is the name or GUID of the repository to automatically use at console startup. Ignored if empty.

### Discovery

Theses properties allow you to tweak the console discovery module. This module finds running nodes by using a multicast 
discovery protocol, in order to provide URI autocompletion for the `connect` command.

* `discovery.enabled` specifies if the discovery module is enabled or not. If it is disabled, URI autocompletion will be unavailable.
* `discovery.group` is the multicast group IP address to use.
* `discovery.port` is the port to use.
* `discovery.ttl` specifies the _time to live_ of the discovery packets sent.
* `discovery.pingInterval` is the rate at which discovery requests are issued. Please be warned that increasing this rate may cause major congestion on your network!

### Display

Theses properties allow you to tweak the display of the console.

* `display.format` specifies the format used to render responses. Possible values are `yaml` and `json`.
* `display.color` specifies if colored rendering is enabled or not.
* `display.pretty` enables tidying of rendered yaml intended for the human user.
* `display.progress` enables progress percentage to be displayed during long IO operations (mainly uploads and downloads).
* `display.http` enables HTTP dialog with current node to be displayed.

### Editor

* `editor` specifies the editor to use to update metadata, as explained before.
