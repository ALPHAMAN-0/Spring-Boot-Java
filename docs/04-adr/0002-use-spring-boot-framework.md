---
status: accepted
date: 2026-04-23
decision-makers: project maintainers
---

# Use Spring Boot 4.0.5 as the application framework

## Context and Problem Statement

The app is a Maven project. Its parent POM is `spring-boot-starter-parent` version 4.0.5, and it uses `spring-boot-maven-plugin`. Web and test support come from Spring Boot starters. Which framework should build the web application?

## Decision Drivers

* Web and test support from starters (`spring-boot-starter-webmvc`, `spring-boot-starter-webmvc-test`)
* The project is a first Spring Boot project (inferred from the project name)

## Considered Options

* Spring Boot 4.0.5 with its parent POM
* Plain Java with the JDK HTTP server
* Jakarta EE or Quarkus

## Decision Outcome

Chosen option: "Spring Boot 4.0.5 with its parent POM", because auto-configuration starts the web server with little code, and the starters bundle the common dependencies (inferred from the code).

### Consequences

* Good, because auto-configuration starts the embedded web server with little code.
* Good, because starters bundle the common dependencies.
* Bad, because behaviour depends on framework conventions, such as component scanning.
* Bad, because the dependency tree is larger than a plain app (inferred).

### Confirmation

`My First Spring Boot Project/pom.xml` declares `spring-boot-starter-parent` 4.0.5 and the `spring-boot-maven-plugin`. The bootstrap class `MyFirstSpringBootProjectApplication.java` carries `@SpringBootApplication`. A change of framework would show in these files.

## Pros and Cons of the Options

### Plain Java with the JDK HTTP server

* Good, because there is no framework to learn (inferred).
* Bad, because there is more code for routing and startup (inferred).

### Jakarta EE or Quarkus

* Good, because the runtime is standard or lighter (inferred).
* Bad, because the tooling differs and the setup is larger for a first project (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `My First Spring Boot Project/pom.xml`, `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplication.java`. The first git evidence is `pom.xml`, added on 2026-04-23. The original reasoning was not recorded; points marked (inferred) are reconstructed. Newer framework releases were not checked (see [R-07](../02-arc42/11-risks-and-technical-debt.md)).
