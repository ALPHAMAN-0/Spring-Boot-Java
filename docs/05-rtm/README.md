# Requirements Traceability Matrix

The repo has no formal requirements list. The requirements below come from the repo notes (`README.md`, `ARCHITECTURE.md` and `CLAUDE.md` at the repo root) and from the code. Where a row says `Inferred from code`, the requirement is read from the code, not written down. They were traced against commit `9f83c1c` on 2026-12-06 by reading only. No build, test or run was done.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Return the fixed text `Hello Siam` for a GET request to the path Hello. | Inferred from code | [§6 Scenario 2](../02-arc42/06-runtime-view.md#scenario-2-get-request-for-hello), [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-use-spring-web-mvc-annotated-controllers.md) | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` | None (no automated test) | Implemented |
| FR-02 | Start as a Spring Boot web application with an embedded server. | `My First Spring Boot Project/pom.xml` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0002](../04-adr/0002-use-spring-boot-framework.md) | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplication.java` | `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java` (context load only) | Implemented |
| FR-03 | A standalone Java program prints `siam`. | `ARCHITECTURE.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-keep-scratch-program-outside-build.md) | `Test/src/Main.java` | None (no automated test) | Implemented |
| FR-04 | Set the application name in configuration. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `My First Spring Boot Project/src/main/resources/application.properties` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Build, test and run through the committed Maven wrapper, with Maven 3.9.14. | `CLAUDE.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0003](../04-adr/0003-build-with-maven-wrapper.md) | `My First Spring Boot Project/mvnw`, `My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties` | None (no automated test) | Unverified |
| NFR-02 | Target Java 17. | Inferred from code | [§2](../02-arc42/02-architecture-constraints.md) | `My First Spring Boot Project/pom.xml` | None (no automated test) | Implemented |
| NFR-03 | The test suite runs and the Spring context loads. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) | `My First Spring Boot Project/pom.xml` | `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java` | Unverified |
| NFR-04 | Package as an executable jar with the Spring Boot Maven plugin. | `My First Spring Boot Project/pom.xml` | [§7](../02-arc42/07-deployment-view.md) | `My First Spring Boot Project/pom.xml` | None (no automated test) | Unverified |
| NFR-05 | Keep the `Test/` scratch program out of the Maven build. | `ARCHITECTURE.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-keep-scratch-program-outside-build.md) | `My First Spring Boot Project/pom.xml` (names no path under `Test/`) | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 9 (4 FR, 5 NFR) |
| With an automated test | 2 (FR-02, NFR-03) |
| Implemented / Partial / Not implemented / Unverified / Removed | 6 / 0 / 0 / 3 / 0 |

New IDs added in this pass: NFR-05.

## Gaps

- **No automated test:** FR-01 (the Hello response is not checked), FR-03, FR-04, NFR-02, NFR-04, NFR-05.
- **Unverified:** NFR-01 (depends on the wrapper downloading Maven over the network), NFR-03 (the test was not run in this pass), NFR-04 (packaging was not run in this pass).
- **Stated but not implemented:** none found.
- **Documentation mismatch:** the root notes draw an edge from the bootstrap class to the configuration file. The code has no such link. This is a mismatch in the notes, not a missing feature. See [R-05](../02-arc42/11-risks-and-technical-debt.md).
