# 12. Glossary

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short note that records one decision. See the [04-adr](../04-adr/README.md) folder. |
| arc42 | The architecture documentation template used in this folder. |
| Bootstrap class | The class annotated `@SpringBootApplication` with a `main` method: `MyFirstSpringBootProjectApplication`. |
| C4 model | The diagram set (context, container, component, code, deployment) in the [03-c4-model](../03-c4-model/README.md) folder. |
| Context test | A test that starts the Spring application context. Here it is `contextLoads`. |
| Embedded server | The web server that runs inside the app. Spring Boot provides it (inferred). |
| JUnit 5 | The Java test framework used by the test class. |
| MADR | Markdown Architectural Decision Records, the format used by the ADRs in this repo. |
| Maven wrapper | The `mvnw` script. It downloads and runs the pinned Maven version. |
| Mermaid | The text-based diagram language used in these docs. |
| REST controller | A class annotated `@RestController`. Its methods return data for HTTP requests. Here it is `MyClass`. |
| RTM | Requirements traceability matrix. See the [05-rtm](../05-rtm/README.md) folder. |
| Scratch program | The plain Java program in the `Test/` folder. It is not part of the Maven build. |
| Spring Boot starter | A dependency bundle, for example `spring-boot-starter-webmvc`. |
| Spring Initializr | The generator that makes a Spring Boot project layout (inferred origin of the layout). |
