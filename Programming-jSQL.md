🔄 Work in progress...

Here are insights on the implemention.
___

### Continuous integration
This software is developed using open source libraries like [Spring](https://spring.io), [Spock](http://spockframework.org) and [Hibernate](https://hibernate.org) and is tested with Github Actions.

Non regression tests run on Docker and in-memory databases and GUI is tested on a VNC screen on Github Actions.

Then quality checks are processed and stored on code quality platform.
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
___
### Unit tests

| Coverage | Code | Mutation |
|--------------|-----|-----------|
| Model      |  [report](http://ron190.github.io/jsql-injection/model/target/site/jacoco/) |          [report](http://ron190.github.io/jsql-injection/model/target/pit-reports/) |
| View |  [report](http://ron190.github.io/jsql-injection/view/target/site/jacoco/) |        [report](http://ron190.github.io/jsql-injection/view/target/pit-reports/) |
___
### Integration tests
___
### Release process