`💉jSQL` runs on 28k lines of code that can break when new code is added, that's why it requires testing to prevent regressions.

1. First the unit tests run and the process stops if any test fails
1. Then the integration tests run, and the process also stops if any test fails
1. Finally a new version is released if all tests pass
___
### Unit tests

Unit testing ensures that lines of code produce the expected result, it warns you when you have broken something while adding new code.

You run unit tests without any external resource, no database, no API, and you can inspect the lines of code that have been triggered during the tests by using the code coverage reports. Code that has been not triggered means either it's useless and can be removed or it does not run as expected.

The following live reports are displaying the code coverage and the mutation coverage for the main `💉jSQL` components :
* the `Model` is responsible of the injection
* the `View` displays the GUI

| Coverage | Code | Mutation |
|-:|-|:-:|
| `Model` | [report](http://ron190.github.io/jsql-injection/model/target/site/jacoco/) | [report](http://ron190.github.io/jsql-injection/model/target/pit-reports/) |
| `View` | [report](http://ron190.github.io/jsql-injection/view/target/site/jacoco/) | [report](http://ron190.github.io/jsql-injection/view/target/pit-reports/) |
___
### Integration tests

Integration testing checks that the components are interacting properly and that they can access the expected external resources.

The following components must properly communicate with each other during integration tests:

* the injection `Model` runs with `JUnit` testing framework
* the `Spring` Web server API and pages are connected to the databases
* the databases are `in-memory` and on `🐳 Docker`
___
### Release

New releases are automatically uploaded to GitHub when all tests pass and when an administrator approves the release.

The new version is then available to download.
___
### Generated documentation

Useful docs are auto-generated every time the code changes.

The Javadoc describes all the classes and methods, the Surefire report lists all unit tests with execution time and the dependency report displays the available version updates.

| | Javadoc | Surefire | Dependencies |
|-:|:-:|:-:|:-:|
| `Model` | [doc](https://ron190.github.io/jsql-injection/model/target/site/apidocs/index.html) | [unit tests](https://ron190.github.io/jsql-injection/model/target/site/surefire-report.html) | [updates](https://ron190.github.io/jsql-injection/model/target/site/dependency-updates-report.html) |
| `View` | [doc](https://ron190.github.io/jsql-injection/view/target/site/apidocs/index.html) | [unit tests](https://ron190.github.io/jsql-injection/view/target/site/surefire-report.html) | [updates](https://ron190.github.io/jsql-injection/view/target/site/dependency-updates-report.html) |
___
### Continuous integration

Running unit tests, running integration tests and releasing a new version are the steps that are executed during the continuous integration process.

Some libraries used for testing are [Spring](https://spring.io), [Spock](http://spockframework.org) and [Hibernate](https://hibernate.org), and :octocat:`GitHub Actions` is the cloud platform that runs the entire process.

Non regression tests run on in-memory and `🐳 Docker` databases and the GUI is tested on `VNC` screen with `GitHub Actions`.

Quality checks are then processed and stored on code quality platforms like `Sonarcloud`, `Codecov`, `Codacy` and `Snyk`.
___
### Architecture
The following diagram shows the global architecture that uses `💉jSQL`, that's the components that run on `GitHub Actions` during the continuous integration.
```mermaid
---
title: Architecture, covered by continuous integration
---
graph
junit(JUnit Tests)
subgraph "jSQL Injection"
    gui(GUI)
    model("💉Model")
end
subgraph Spring
    apis([/api])
    admin([/admin-page])
end
subgraph Memory
    memory-other[("
        SQLite H2
        HSQLDB
        Derby
    ")]   
end
subgraph Docker
    subgraph Apache + PHP
        direction LR
        mysql[(MySQL)]
        shell(["/shell.php"])
        passwd(["/etc/passwd"])   
    end   
end
subgraph Docker2 [Docker]
    docker-other[("
        SQL Server
        PostgreSQL 
        Neo4j Db2
        Cubrid
    ")]   
end
gui -. "call" .-> shell
mysql -. create .-> shell
mysql -. read .-> passwd
junit -.-> gui
junit --> model
model & gui -.-> admin
model --> apis
apis --> Docker & Docker2 & Memory
```
___
<div align=right>Previous topic: [[Databases]], Next topic: [[Install]]</div>