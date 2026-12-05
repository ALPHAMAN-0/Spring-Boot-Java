# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| ADR | Architecture Decision Record. A short note that records one decision. See the [adr/](../adr/README.md) folder. |
| arc42 | The architecture documentation template used in this folder. |
| Bootstrap class | The class annotated `@SpringBootApplication` with a `main` method. |
| Context test | A test that starts the Spring application context. Here it is `contextLoads`. |
| Embedded server | The web server that runs inside the app. Spring Boot provides it (inferred). |
| JUnit 5 | The Java test framework used by the test class. |
| Maven wrapper | The `mvnw` script. It downloads and runs the pinned Maven version. |
| Mermaid | The text-based diagram language used in these docs. |
| REST controller | A class annotated `@RestController`. Its methods return data for HTTP requests. |
| RTM | Requirements traceability matrix. See the [requirements](../requirements/traceability-matrix.md) folder. |
| Scratch program | The plain Java program in the `Test/` folder. It is not part of the Maven build. |
| Spring Boot starter | A dependency bundle, for example `spring-boot-starter-webmvc`. |
| Spring Initializr | The generator that makes a Spring Boot project layout (inferred origin of the layout). |
