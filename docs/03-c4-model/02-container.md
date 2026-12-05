# C4 Level 2: Container, My First Spring Boot Project

This diagram zooms into the system box. It shows the two containers: the running Spring Boot app and the Maven wrapper that builds and starts it. It is for technical people.

```mermaid
flowchart TB
    client(["<b>Client</b><br/>[Person]"])
    dev(["<b>Developer</b><br/>[Person]"])
    subgraph boundary ["My First Spring Boot Project [Software System]"]
        app["<b>Spring Boot App</b><br/>[Container: Java 17, Spring Boot 4.0.5]<br/>Serves the Hello endpoint"]
        mvnw["<b>Maven Wrapper</b><br/>[Container: mvnw script, Maven 3.9.14]<br/>Compiles, tests and packages the app"]
    end
    central["<b>Maven Central</b><br/>[External System]<br/>Supplies Maven and library files"]

    client -->|"Sends GET request for Hello using<br/>[HTTP, port 8080 (inferred)]"| app
    dev -->|"Runs spring-boot:run, test and package using<br/>[shell]"| mvnw
    mvnw -->|"Packages and starts the app using<br/>[JVM] (inferred)"| app
    mvnw -->|"Downloads Maven and libraries using<br/>[HTTPS]"| central

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class client,dev c4person
    class app,mvnw c4container
    class central c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Spring Boot App | Container | Java 17, Spring Boot 4.0.5, embedded server | Serves the Hello endpoint |
| Maven Wrapper | Container | `mvnw` script, Maven 3.9.14 | Compiles, tests, packages and runs the app |
| Client | Person | HTTP client | Calls the endpoint |
| Developer | Person | Shell | Runs the build commands |
| Maven Central | External system | Maven repository (inferred) | Supplies Maven and libraries |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Client | Spring Boot App | Sends GET request for Hello | HTTP, default port 8080 (inferred) |
| Developer | Maven Wrapper | Runs `spring-boot:run`, `test` and `package` | Shell |
| Maven Wrapper | Spring Boot App | Packages the app and starts it | JVM (inferred) |
| Maven Wrapper | Maven Central | Downloads Maven and libraries | HTTPS |

Level 3 is in [03-component.md](03-component.md).

**Evidence:** `My First Spring Boot Project/pom.xml`, `My First Spring Boot Project/mvnw`, `My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties`, `My First Spring Boot Project/src/main/resources/application.properties`
