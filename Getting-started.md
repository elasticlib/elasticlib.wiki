Get started in 5 minutes! This page explains how you can quickly get started using ElasticLib.

## Requirements

* A Unix like operating system or Windows
* Java 8
* Maven, if you want to build ElasticLib from source 

## Installing

Simply unzip the ElasticLib release archive to the installation folder of your choice. You may want to add the `<install_dir>/elasticlib/bin/` directory to your PATH.

If you want to build ElasticLib from source, first clone the ElasticLib GitHub repository on your local computer. Cd into cloned root directory and run a Maven build:

```
$ mvn install
```

After the build has completed, the release archive will be available in the target directory of the distribution sub-module, that is `elasticlib-distribution/target/elasticlib.zip`.

## Using

### Unix

Start a node on local host by typing:

```
$ elasticlibd start
```

Then, in order to begin a console session, type:

```
$ elasticlib
```

### Windows

On windows, you first have to install an ElasticLib node as a service. To this end, type:

```
> elasticlibd.cmd install
```

After that, start the installed service by typing:

```
> elasticlibd.cmd start
```

Then, in order to begin a console session, type:

```
> elasticlib.cmd
```

From there, please consult the [console user guide](Console-user-guide), which is structured as an introducing tutorial.
