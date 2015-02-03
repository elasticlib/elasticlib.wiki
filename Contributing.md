This page is intended to provides you some guidelines on how to contribute to ElasticLib.
You can do this by the following ways:
* Report issues
* Improve the documentation
* Submit a pull-request



## Reporting issues

Github issues should only be used to report bugs or to requests new features.
For everything else, like general questions or suggestions, please do not 
hesitate to contact me by sending an email to guillaume.masclet@yahoo.fr.

Before opening a new issue, please check that your problem has not yet been reported
in the issue tracker. If this is the case, you may want to add an informative comment
to the existing issue.

Please detail any feature you may request. If you would like to request several
unrelated features, please open one issue per feature.

If you want to report a bug, please include as much information as possible on how to
reproduce it. If applicable, include related error log messages too. Explain what should
be the expected behaviour.



## Improving the documentation

Documentation is an important aspect of any software and there is always room for 
improvement. For any minor fix like misspelling one, do not hesitate to directly 
edit this wiki. Please add a short message explaining your change, using present 
imperative tense. If you would like any make major change to the documentation, 
I appreciate be contacted first. Please send me an email explaining what you would 
like to change so we may discuss about it.



## Submitting a pull-request

For any code contribution, please use the Github standard pull-request workflow :
* [Fork the ElasticLib repository](http://help.github.com/fork-a-repo/)
* Do some changes
* [Open a pull-request]([http://help.github.com/send-pull-requests/)

In order to submit code, or simply hack ElasticLib for fun, It's recommended to be 
confortable with Java, since it is written in this langage. Additionnality, knowing
the Maven build system is a definite plus. Depending on which part of the code you 
plan to hack, you may also need to have some knowledge on how work some 
third party libraries.

Please consult the [[Getting started page|Getting started]] in order to see how to get the source code
and run a build.

Note: by contributing code to the ElasticLib project in any form, including sending
a pull request via Github, a code fragment or patch via private email or any other mean,
you agree to release your code under the terms of the Apache license, version 2.0 that you
can find in the LICENSE.txt file included in the ElasticLib source distribution.



## Recommandations

Your submission should meet the following criterias to be included:
* Write Javadoc for any public method, field, class, etc.
* Please respect the existing formatting and code general layout.
* If applicable, add unit or integration tests related to your change.

Additionnaly, it is appreciated that you respect general code quality good practices:
* Avoid to duplicate code.
* Provide meaningfull names to variable, methods, etc.
* Manage code complexity by not letting classes or methods become to big.
* Anything else you may find relevant!

Concerning commits, please respect these general rules:
* A commit has to correspond to a logical atomic chamge. If you notice that you
have currently several unrelated changes to commit, please make a commit per change.
* Always provide a message explaining the purpose of your commit. It should allow
anyone to quickly understand what does the commit without having to read code.
* Use the present imperative tense in your commit messages. 
* The first line is a summary of 50-72 characters, starting with a capital letter
and NOT ending with a period.
* The second line is blank, and subsequential lines should contain a detailed description
of the change, wrapped to 72 characters.

## Code base organization

ElasticLib is a multi-modules Maven project:

* The parent project `elasticlib` defines modules, dependency management and shared configuration.
* `elasticlib-common` contains code shared by the node and the console applications.
* `elasticlib-node` is the node app module.
* `elasticlib-console` is the console app module
* `elasticlib-distribution` is a module which generates a distribuable archive of the project.

Each module is organized following the Maven conventions.



## Tests

Overall test coverage is currently around 55% with almost 600 tests.

* The `elasticlib-common` module is covered at 80%, mainly with unit tests.
Unit tests are easy to write for this module code base because it does not depend on any
external resource on the file-system or the network. Being used by all other modules, it is of
primary importance for this module to have a good test coverage.

* The `elasticlib-node` module is covered at 55%, mostly with integration tests.
Writing unit tests is a pain for this module as most parts of its code base depend on external
resources which should be mocked. For this reason, tests of this modules are mostly integration ones:
resources and underlying components are generally not mocked.

* The `elasticlib-console` module is only covered at 25%, consisting of unit tests on sensitive
parts of its code base. At this point, the ratio of the cost associated with the maintenance of a
larger set of tests and what it can bring has not been deemed interesting for this module. However
it could change in the future.
