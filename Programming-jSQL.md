The app runs on 27k lines of code that can break anytime when code is added therefore it requires tests to prevent regressions:

1. Unit tests run and process stops if any failure is detected
1. Then integration tests run, and process also stops if any test fails
1. Finally a new version is released if all tests pass

> [!NOTE]
> `💉jSQL` is opened to programmers, contact the developer directly or open a PR on GitHub, also you can review the list of new features on [Projects](https://github.com/ron190/jsql-injection/projects) and [Roadmap](https://github.com/ron190/jsql-injection/wiki/Roadmap).

## Unit tests

Unit testing ensures that lines of code produce the expected result, it warns you when you break something while adding new code.

You run unit tests without any external resource, no database, no API, and you can inspect the lines of code that have been triggered during the tests by using the code coverage reports.

Untriggered code means either it's useless or it does not run as expected.

## Integration tests

Integration testing checks that the components interact properly and validate that they access the expected external resources.

The following components must properly communicate during the integration tests on :octocat:`GitHub Actions`:

* the `View` displays the GUI, interacts with `Model` and runs on `VNC` screen
* the injection `Model` runs with `JUnit` testing framework and calls `Spring` APIs
* the `Spring` Web server and vulnerable APIs and pages are connected to the databases
* the databases are `in-memory` and on `🐳Docker`, all available for injection

## Release

New releases are automatically uploaded to GitHub when all tests pass and when an administrator approves the release.

The new version is then available to download, also 3rd party platforms like Kali Linux and Packetstorm are pulling the release to share the info on their site.

## Generated documentation — [Maven site](https://ron190.github.io/jsql-injection/site/index.html)

Every time the code changes and the tests run fine then the Maven docs and metrics are auto-generated and published on GitHub:
- Javadoc describes classes and methods
- Surefire and Failsafe reports reviews the unit tests and integration tests with execution time
- Dependency reports lists the available version updates, and much more

> [!TIP]
> Open [Maven site](https://ron190.github.io/jsql-injection/site/index.html) for detailed metrics describing the internal modules `Model` and `View`.

### 3rd party documentation
External platforms are also triggered on commit and produce additional reports:
* [Sonar report](https://sonarcloud.io/project/overview?id=ron190%3Ajsql-injection) measures code complexity, duplication and code smell
* [Codecov report](https://app.codecov.io/gh/ron190/jsql-injection) displays code coverage graphically 
* [Codacy report](https://app.codacy.com/gh/ron190/jsql-injection) processes additional quality rules

## Architecture
The following diagram shows the global `💉jSQL` architecture, it describes the components that run on `GitHub Actions` during the CI/CD process:
```mermaid
graph
junit(JUnit Tests)
subgraph jSQL Injection
    gui(GUI)
    model("💉Model")
end
subgraph Spring
    api([/api])
    admin([/admin-page])
end
subgraph Memory
    memory-other[("
        Derby Mckoi
        SQLite H2
        HSQLDB
    ")]   
end
subgraph DockerLamp [Docker]
    subgraph "Apache + PHP<br>Connect: pdo mysqli mysql"
        direction LR
        mysql[(MySQL Postgres)]
        shell(["/exploit"])
        passwd(["/file"])  
        udf(["/udf"])   
    end   
end
subgraph DockerDdbOnly [Docker]
    docker-other[("
        Oracle Cubrid 
        Informix Sybase
        SqlServer Db2
        Postgres Mimer
        Firebird Neo4j
        Vertica
    ")]   
end
gui -. "call" .-> shell
mysql -. create .-> shell
mysql -. add .-> udf
mysql -. read .-> passwd
junit -.-> gui
junit --> model
model & gui -.-> admin
model --> api
api --> mysql & DockerDdbOnly & Memory
```
___
<div align=right>Previous topic: [[Database]], Next topic: [[Test script]]</div>