# ADR-0004: Expose HTTP with Spring Web MVC annotated controllers

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app's only HTTP feature is one GET endpoint that returns text. The web dependency is `spring-boot-starter-webmvc` (`My First Spring Boot Project/pom.xml`). The class `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` uses `@RestController` and `@GetMapping("Hello")`.

## Decision
We expose HTTP endpoints as methods on classes annotated with `@RestController`. Each method is mapped with `@GetMapping`.

## Alternatives Considered
### Alternative 1: Spring WebFlux (reactive stack)
- **Pros**: non-blocking request handling (inferred).
- **Cons**: a different programming model to learn.
- **Why not**: the repo does not say (inferred). The app has no reactive code.

### Alternative 2: Functional routing with router functions
- **Pros**: routes are written as code, not annotations (inferred).
- **Cons**: less common style in Spring Boot tutorials (inferred).
- **Why not**: the repo does not say (inferred).

## Consequences
### Positive
- One method per endpoint, and Spring turns the returned `String` into the response body.

### Negative
- Controllers are found by component scanning, so they must sit under the bootstrap class package (inferred).

### Risks
- The endpoint has no direct test. See [R-01](../architecture/11-risks-and-technical-debt.md).
