#How to build and test

## Build
### Prerequisite

If you're compiling from c.l.i. (terminal) you have to have the following

* `echo $JAVA_HOME` should yield some path to your where you have your JDK.
* `mvn --version` should show something like
```
Apache Maven 3.0.5
Maven home: /usr/share/maven
...
```

### How to test

#### "introduction to maven lifecycle"

The maven lifecycle consists of a few steps that each depend on each other. 
the dependeny are as follows.

1.     validate - validate the project is correct and all necessary information is available
2.     compile - compile the source code of the project
3.     test - test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed
4.     package - take the compiled code and package it in its distributable format, such as a JAR.
5.     integration-test - process and deploy the package if necessary into an environment where integration tests can be run
6.     verify - run any checks to verify the package is valid and meets quality criteria
7.     install - install the package into the local repository, for use as a dependency in other projects locally
8.     deploy - done in an integration or release environment, copies the final package to the remote
repository for sharing with other developers and projects.

for more details click [here!](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)

For the stage the automatabuilder is a.t.m we only need to use `mvn test` which will execute 1, 2 and 3 . 
and you'll hopefully get something like 

```
Results :

Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 2.253s
```

after you see this you're _approved_ to push your branch and do a pull request ;)