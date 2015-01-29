Get started in 5 minutes! This page explains how you can quickly get started using ElasticLib.

## Requirements

* A Unix like operating system
* Java 8
* Maven

## Installing

First clone the ElasticLib GitHub repository on your local computer. Cd into cloned root directory and run a Maven build:

```
$ mvn install
```

From there, unzip the zip archive from the target directory of the distribution sub-module to the installation folder of your choice:

```
$ unzip elasticlib-distribution/target/elasticlib.zip -d <install_dir>
```

You may want to add the <install_dir>/elasticlib/bin/ directory to your PATH.

## Using

Start a node on local host by typing:

```
$ elasticlibd start
```

Then, in order to begin a console session, type:

```
$ elasticlib
```

From there, please consult the [console user guide](Console-user-guide), which is structured as an introducing tutorial.
