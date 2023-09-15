# KeY -- Deductive Java Program Verifier

[![Tests](https://github.com/KeYProject/key/actions/workflows/tests.yml/badge.svg)](https://github.com/KeYProject/key/actions/workflows/tests.yml) [![CodeQL](https://github.com/KeYProject/key/actions/workflows/codeql.yml/badge.svg)](https://github.com/KeYProject/key/actions/workflows/codeql.yml) [![CodeQuality](https://github.com/KeYProject/key/actions/workflows/code_quality.yml/badge.svg)](https://github.com/KeYProject/key/actions/workflows/code_quality.yml) 
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/7794/badge)](https://www.bestpractices.dev/projects/7794)

This repository is the home of the interactive theorem prover KeY, which allows you to apply formal verification techniques on Java programs. KeY comes as a standalone GUI application, which allows you to verify the functional of Java using the Java Modeling Language. But KeY can also be used as a library. 

For more information refer to the 

* [Homepage](https://key-project.org) 
* [The second KeY book](https://www.key-project.org/thebook2/)
* [Developer Documentation](https://keyproject.github.io/key-docs/)
* Success Stories: [Bug found in TimSort](http://www.envisage-project.eu/proving-android-java-and-python-sorting-algorithm-is-broken-and-how-to-fix-it/), [Verification of `java.util.IdentityHashMap`](https://doi.org/10.1007/978-3-031-07727-2_4), [Google Award for bug in `LinkedList`](https://www.key-project.org/2023/07/23/cwi-researchers-win-google-award-for-finding-a-bug-in-javas-linkedlist-using-key/)


You can find the releases on [Github](https://github.com/keyproject/key/releases) or on [Maven Central](https://mvnrepository.com/artifact/org.key-project)

Feel free to use the project templates to get starting using KeY:

* [For Verification Projects](https://github.com/KeYProject/verification-project-template)
* [Using as a Library](https://github.com/KeYProject/key-java-example)
* [Using as a Symbolic Execution](https://github.com/KeYProject/key-symbex-example)



# Help Requests, Issues and Bug Reports

If you encounter problems, feel free to them in. 

* For bug reports you should use the [issue tracker](https://github.com/KeYProject/key/issues). 
  If you may want to send confidential information or file in a vulnerability, you should use <support@key-project.org>. 

* For discussions, you may want to subscribe and use the mailing list <key-all@lists.informatik.kit.edu> or just use 
  [Github discussions](https://github.com/KeYProject/key/discussions)

## Requirements

* Hardware: >=2 GB RAM
* Operating System: Linux/Unix, MacOSX, Windows
* Java 17+ since KeY 2.12.0
  * Version 11 for KeY 2.12.0 or older release
* Optionally, KeY can make use of the following binaries:
  * SMT Solvers: [Z3](https://github.com/Z3Prover/z3#z3), [CVC5](https://cvc5.github.io/), [CVC4](https://cvc4.github.io/) [Princess](http://www.philipp.ruemmer.org/princess.shtml)

## Building 

KeY is build with [gradle](https://gradle.org) and therefore follows the 
[Maven's standard folder layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html).
KeY consists of multiple modules. Modules starting with `key.` contains a core component of KeY, in contrast optional extensions start with `keyext.`. The modules `key.util`, `key.core` and `key.ui` are the base for the product "KeY Prover". Special care is needed
if you plan to make changes here.

### Obtain a runnable version of KeY

You can create the single jar-version, aka *fat jar*, of KeY with `./gradlew :key.ui:shadowJar`. The file is generated in `key.ui/build/libs/key-*-exe.jar`.

Further tasks of generated are 

* `./gradlew key.ui:run` to start the the user interface directly. You can submit program arguments with `--args`, e.g., `./gradlew key.ui:run --args='--experimental'`.

* Execute all tests with `./gradlew test` or `./gradlew testFast`. Be aware that this will usually take multiple hours to complete.

# Contributing KeY

Feel free to submit [Pull Requests](https://github.com/KeYProject/key/pulls) via Github. Pull Requests are assessed using an automatically tests, formatting and static source checkers. More guideline and documentation for the KeY development can be found under
[key-docs](https://keyproject.github.io/key-docs/devel/).