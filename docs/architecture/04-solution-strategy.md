# 4. Solution strategy

| Concern | Choice | Evidence | Record |
|---------|--------|----------|--------|
| Application framework | Spring Boot 4.0.5 | `My First Spring Boot Project/pom.xml` | [ADR-0002](../adr/0002-use-spring-boot-framework.md) |
| HTTP style | Spring Web MVC with annotated controllers | `spring-boot-starter-webmvc` dependency; `@RestController` and `@GetMapping` in `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` | [ADR-0004](../adr/0004-use-spring-web-mvc-annotated-controllers.md) |
| Build tool | Maven, run through the committed wrapper | `My First Spring Boot Project/pom.xml` and `My First Spring Boot Project/mvnw` | [ADR-0003](../adr/0003-build-with-maven-wrapper.md) |
| Java version | Java 17 | Property `java.version` in `My First Spring Boot Project/pom.xml` | No separate ADR; a single property (see [section 2](02-architecture-constraints.md)) |
| Scratch program | Kept outside the Maven build | `CLAUDE.md` and `ARCHITECTURE.md` at the repo root | [ADR-0005](../adr/0005-keep-scratch-program-outside-build.md) |
| Persistence, security, messaging | None chosen | No such dependency in `My First Spring Boot Project/pom.xml` | No ADR: nothing was chosen |

Code layout: one Maven module with the standard Spring Boot layout (inferred). See [section 5](05-building-block-view.md).
