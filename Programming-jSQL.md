jSQL runs on 28k lines of code that can break when adding new code, that's why it requires testing to prevent any regression.

1. First you run unit tests, the process stops if any test breaks
1. Then you run integration tests, the process also stops if any test breaks
1. Finally you can release a new version if both unit and integration tests passed
___
### Unit tests

Unit testing ensures that lines of code produce the expected result, it warns you when you have broken something while adding new code.

You run unit tests locally without any external resource, no database, no API, and you can inspect the lines of code that have been triggered during the tests by using the coverage reports.

The following live reports are displaying the code coverage and the mutation coverage for the main jSQL components, the Model that's responsible for the injection and the View that displays the GUI.

| Coverage | Code | Mutation |
|--------------|-----|-----------|
| Model      |  [report](http://ron190.github.io/jsql-injection/model/target/site/jacoco/) |          [report](http://ron190.github.io/jsql-injection/model/target/pit-reports/) |
| View |  [report](http://ron190.github.io/jsql-injection/view/target/site/jacoco/) |        [report](http://ron190.github.io/jsql-injection/view/target/pit-reports/) |
___
### Integration tests

Integration testing checks that the code components are interacting properly and access external resources correctly.

Following components must properly communicate during integration tests:

* jSQL injecting model
* Server API and pages that are connected to database
* Various database
___
### Release

New releases are created on GitHub and are available to download when all tests have passed.
___
### Continuous integration

Running unit tests, running integration tests and releasing a new version are the steps of the continuous integration process.

Some libraries used for testing jSQL are [Spring](https://spring.io), [Spock](http://spockframework.org) and [Hibernate](https://hibernate.org), and GitHub Actions is the cloud platform that runs the entire process.

Non regression tests run on Docker and in-memory databases and GUI is tested on VNC screen with GitHub Actions.

Then quality checks are processed and stored on code quality platforms.

```mermaid
---
title: Architecture, covered by DevOps pipeline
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