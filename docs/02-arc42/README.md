# Architecture (arc42)

This folder follows the [arc42](https://arc42.org) template, with one file per section. The repository is small, so most sections are short. A section that has nothing to say says so in one line.

Spring-Boot-Java is a small learning project. Its main part is a Maven Spring Boot app in the folder `My First Spring Boot Project`. The app has one REST endpoint (`GET /Hello`) and one context test. A separate plain Java program in the `Test/` folder is not part of the Maven build.

## Sections

| § | Section | What it says for this project |
|---|---------|-------------------------------|
| 01 | [Introduction and goals](01-introduction-and-goals.md) | The app's purpose, its key features, quality goals and stakeholder roles |
| 02 | [Architecture constraints](02-architecture-constraints.md) | Java 17, Spring Boot 4.0.5, the Maven wrapper, and the naming and build conventions |
| 03 | [Context and scope](03-context-and-scope.md) | Who calls the app and how, the build's link to Maven Central, and what is out of scope |
| 04 | [Solution strategy](04-solution-strategy.md) | Framework, HTTP style, build tool and how each choice links to an ADR |
| 05 | [Building block view](05-building-block-view.md) | The source files and their responsibilities, with their paths |
| 06 | [Runtime view](06-runtime-view.md) | Application start, the Hello request and the context test |
| 07 | [Deployment view](07-deployment-view.md) | How the app is built and run locally; no hosting is defined |
| 08 | [Crosscutting concepts](08-crosscutting-concepts.md) | Configuration, dependency injection, web layer, testing; the rest are not applicable |
| 09 | [Architecture decisions](09-architecture-decisions.md) | The five ADRs, with status and date |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and three scenarios; no numeric targets are set |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Untested endpoint, fixed greeting, tracked IDE files, and more |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs |

## Quick tour

For a ten-minute overview, read §1 (introduction), §3 (context), §4 (solution strategy) and §5 (building blocks). The diagrams are in the [C4 model](../03-c4-model/README.md).

**Evidence:** `My First Spring Boot Project/pom.xml`, `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/`, `docs/04-adr/`
