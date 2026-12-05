# 2. Architecture constraints

## Technical constraints

| Constraint | Evidence |
|------------|----------|
| Java 17 | Property `java.version` in `My First Spring Boot Project/pom.xml` |
| Spring Boot 4.0.5 as the parent POM | `My First Spring Boot Project/pom.xml` |
| Maven build through the committed wrapper | `My First Spring Boot Project/mvnw` and `My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties` |
| Maven 3.9.14 is downloaded from the URL in the wrapper properties | `My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties` |
| First wrapper run needs network access to download Maven (inferred) | Wrapper properties |
| No database, no message broker, no external API client | No such dependency in `My First Spring Boot Project/pom.xml` |

## Organisational constraints

Not applicable: the repo names no team, approval process or hosting constraint.

## Conventions

- Package name `com.example.myfirstspringbootproject`, the Spring Initializr default (inferred).
- The bootstrap class is named `MyFirstSpringBootProjectApplication`, following the `<Name>Application` pattern.
- Build with the wrapper, not a bare `mvn`. Source: `CLAUDE.md` and `ARCHITECTURE.md` at the repo root.
- The `Test/` folder stays outside the Maven build. Source: `CLAUDE.md` and `ARCHITECTURE.md` at the repo root.
