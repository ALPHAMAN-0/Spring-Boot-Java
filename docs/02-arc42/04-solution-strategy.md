# 4. Solution strategy

The app is one Maven module with the standard Spring Boot layout (inferred). Each choice below links to the ADR that records it.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Application framework | Spring Boot 4.0.5 with its parent POM, from `My First Spring Boot Project/pom.xml` | [ADR-0002](../04-adr/0002-use-spring-boot-framework.md) |
| HTTP style | Spring Web MVC with annotated controllers (`@RestController`, `@GetMapping`) in `MyClass.java` | [ADR-0004](../04-adr/0004-use-spring-web-mvc-annotated-controllers.md) |
| Build tool | Maven 3.9.14, run through the committed wrapper (`mvnw`) | [ADR-0003](../04-adr/0003-build-with-maven-wrapper.md) |
| Java version | Java 17, set by the `java.version` property in `pom.xml` | No separate ADR: a single property (see [§2](02-architecture-constraints.md)) |
| Scratch program | Kept outside the Maven build | [ADR-0005](../04-adr/0005-keep-scratch-program-outside-build.md) |
| Quality goals | Maintainability, reliability and portability, as in [§1](01-introduction-and-goals.md) | Met by the standard layout, the pinned wrapper and the context test. No ADR. |
| Persistence, security, messaging | None chosen | No such dependency in `pom.xml`. No ADR: nothing was chosen. |
| Deployment | Local run from the Maven build. No hosting target. | No ADR. See [§7](07-deployment-view.md). |

**Evidence:** `My First Spring Boot Project/pom.xml`, `My First Spring Boot Project/mvnw`, `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java`, `CLAUDE.md`
