`💉jSQL` runs on 28k lines of code that can break anytime when code is added therefore it requires tests to prevent regressions.

1. Unit tests run and process stops if any failure is detected
1. Then integration tests run, and process also stops if any test fails
1. Finally a new version is released if all tests pass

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
* the databases are `in-memory` and on `🐳 Docker`, open to injection

## Release

New releases are automatically uploaded to GitHub when all tests pass and when an administrator approves the release.

The new version is then available to download, also 3rd party platforms like Kali Linux and Packetstorm are pulling the release to share the info on their site.

## Generated documentation — Open `💉jSQL` [Maven site](https://ron190.github.io/jsql-injection/site/index.html)

Every time the code changes and the tests on both components are running fine then the Maven docs and metrics are auto-generated and published on GitHub:
- Javadoc describing classes and methods
- Surefire and Failsafe reports to review unit tests and integration tests with execution time
- dependency report listing available version updates, and more

> [!NOTE]
> Open [Maven site](https://ron190.github.io/jsql-injection/site/index.html) for detailed metrics describing the internal modules `Model` and `View`.

### Additional docs
- Code coverage to identify code not tested
- Mutation coverage to identify conditions corner cases

| | Code<br>Coverage | Mutation<br>Coverage |
|-:|:-:|:-:|
| `Model` | [report][model-coverage] | [report][model-mutation] |
| `View` | [report][view-coverage] | [report][view-mutation] |

[model-coverage]: http://ron190.github.io/jsql-injection/model/target/site/jacoco/
[model-mutation]: http://ron190.github.io/jsql-injection/model/target/pit-reports/

[view-coverage]: http://ron190.github.io/jsql-injection/view/target/site/jacoco/
[view-mutation]: http://ron190.github.io/jsql-injection/view/target/pit-reports/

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
<div align=right>Previous topic: [[Databases]], Next topic: [[Test scripts]]</div>