---
status: accepted
date: 2026-04-23
decision-makers: project maintainers
---

# Expose HTTP with Spring Web MVC annotated controllers

## Context and Problem Statement

The app's only HTTP feature is one GET endpoint that returns text. The web dependency is `spring-boot-starter-webmvc`. How should HTTP endpoints be written in this app?

## Decision Drivers

* One simple endpoint with a text response
* The style used in Spring Boot tutorials (inferred)

## Considered Options

* Spring Web MVC with annotated controllers
* Spring WebFlux (reactive stack)
* Functional routing with router functions

## Decision Outcome

Chosen option: "Spring Web MVC with annotated controllers", because the starter provides it, one method per endpoint is the simplest form, and the app has no reactive code (inferred).

### Consequences

* Good, because each endpoint is one method, and Spring turns the returned `String` into the response body.
* Bad, because controllers are found by component scanning, so they must sit under the bootstrap class package (inferred).

### Confirmation

`My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` is the only controller. It is annotated `@RestController` with `@GetMapping("Hello")`. The context test loads the application but does not call the endpoint, so the routing is not tested (see [R-01](../02-arc42/11-risks-and-technical-debt.md)).

## Pros and Cons of the Options

### Spring WebFlux (reactive stack)

* Good, because request handling is non-blocking (inferred).
* Bad, because it is a different programming model to learn.

### Functional routing with router functions

* Good, because routes are written as code, not annotations (inferred).
* Bad, because it is a less common style in Spring Boot tutorials (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `My First Spring Boot Project/pom.xml`, `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java`. The first git evidence is `MyClass.java`, added on 2026-04-23. The original reasoning was not recorded; points marked (inferred) are reconstructed.
