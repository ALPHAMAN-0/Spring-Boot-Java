# ADR-0002: Use Spring Boot as the application framework

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app is a Maven project. Its parent POM is `spring-boot-starter-parent` version 4.0.5, and it uses `spring-boot-maven-plugin` (`My First Spring Boot Project/pom.xml`). The package and class names follow the Spring Initializr layout (inferred). The project name calls it a first Spring Boot project. Web and test support come from Spring Boot starters.

## Decision
We use Spring Boot 4.0.5, with its parent POM, to build the web application.

## Alternatives Considered
### Alternative 1: Plain Java with the JDK HTTP server
- **Pros**: no framework to learn. Fewer dependencies (inferred).
- **Cons**: more code for routing and startup.
- **Why not**: the repo does not say (inferred). The project name points to learning Spring Boot.

### Alternative 2: Jakarta EE or Quarkus
- **Pros**: standard or lighter runtime (inferred).
- **Cons**: different tooling and more setup for a first project (inferred).
- **Why not**: the repo does not say (inferred).

## Consequences
### Positive
- Auto-configuration starts the web server with little code.
- Starters bundle the common dependencies.

### Negative
- Behaviour depends on framework conventions, such as component scanning.
- A larger dependency tree than a plain app (inferred).

### Risks
- The parent version is pinned to 4.0.5. Upgrades may need code changes. Newer versions were not checked, because there was no network access.
