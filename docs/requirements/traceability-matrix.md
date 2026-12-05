# Requirements traceability matrix

## Where the requirements come from

The repo has no requirements list. The requirements below come from the repo notes (`README.md`, `ARCHITECTURE.md` and `CLAUDE.md` at the repo root) and from the code. Where a row says `Inferred from code`, the requirement is read from the code, not written down.

This pass was static reading only. No build, test or run was done.

## Status legend

- **Implemented**: the code shows it.
- **Partial**: the code shows some of it.
- **Not implemented**: it is described in the docs but missing from the code.
- **Unverified**: it cannot be checked by reading alone. Build and run were not done.

## Matrix

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Return the fixed text `Hello Siam` for a GET request to the path Hello. | Inferred from code | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-use-spring-web-mvc-annotated-controllers.md) | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` | None (no automated test) | Implemented |
| FR-02 | Start as a Spring Boot web application with an embedded server. | `My First Spring Boot Project/pom.xml` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0002](../adr/0002-use-spring-boot-framework.md) | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplication.java` | `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java` (context load only) | Implemented |
| FR-03 | A standalone Java program prints `siam`. | `ARCHITECTURE.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-keep-scratch-program-outside-build.md) | `Test/src/Main.java` | None (no automated test) | Implemented |
| FR-04 | Set the application name in configuration. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `My First Spring Boot Project/src/main/resources/application.properties` | None (no automated test) | Implemented |
| NFR-01 | Build, test and run through the committed Maven wrapper, with Maven 3.9.14. | `CLAUDE.md` | [§7](../architecture/07-deployment-view.md), [ADR-0003](../adr/0003-build-with-maven-wrapper.md) | `My First Spring Boot Project/mvnw`, `My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties` | None (no automated test) | Unverified |
| NFR-02 | Target Java 17. | Inferred from code | [§2](../architecture/02-architecture-constraints.md) | `My First Spring Boot Project/pom.xml` | None (no automated test) | Implemented |
| NFR-03 | The test suite runs and the Spring context loads. | Inferred from code | [§10](../architecture/10-quality-requirements.md) | `My First Spring Boot Project/pom.xml` | `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java` | Unverified |
| NFR-04 | Package as an executable jar with the Spring Boot Maven plugin. | `My First Spring Boot Project/pom.xml` | [§7](../architecture/07-deployment-view.md) | `My First Spring Boot Project/pom.xml` | None (no automated test) | Unverified |

## Coverage summary

- Requirements: 8 in total, 4 functional (FR) and 4 non-functional (NFR).
- With automated tests: 2 (FR-02 and NFR-03). Both only check that the Spring context loads.
- Status: 5 Implemented, 3 Unverified, 0 Partial, 0 Not implemented.

## Gaps

### Requirements without automated tests

- FR-01: no test checks the Hello response.
- FR-03, FR-04, NFR-01, NFR-02 and NFR-04 have no automated test.

### Documented features missing from the code

- None found. The repo notes describe the Maven commands and the `Test/` folder, and both exist.
- The root notes draw an edge from the bootstrap class to the configuration file. The code has no such link. This is a mismatch in the notes, not a missing feature. See [R-04](../architecture/11-risks-and-technical-debt.md).
