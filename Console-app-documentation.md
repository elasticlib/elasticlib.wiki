The console app lets you access a node throught the command line. It can be started with the following command:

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

where `[COMMAND_NAME]` is the name of the command you are looking help for. Quotes may be omitted if the name of this command does not contains any space.

## Miscellaneous features

* Commands and most parameters may be autocompleted by typing the tab key.
* Commands history is accessible with the up and down arrow keys.
* An OS specific command may be executed by prefixing it with an exclamation mark.
* Ctrl+C exits the console and Ctrl+L clears the screen.
* Built-in versions of the `ls`, `cd` and `pwd` commands are provided.
