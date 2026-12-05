# Architecture Decision Records

This folder records the significant technical decisions of Spring-Boot-Java in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. Each file follows [template.md](template.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-spring-boot-framework.md) | Use Spring Boot 4.0.5 as the application framework | accepted | 2026-04-23 |
| [0003](0003-build-with-maven-wrapper.md) | Build with the committed Maven wrapper | accepted | 2026-04-23 |
| [0004](0004-use-spring-web-mvc-annotated-controllers.md) | Expose HTTP with Spring Web MVC annotated controllers | accepted | 2026-04-23 |
| [0005](0005-keep-scratch-program-outside-build.md) | Keep the scratch Java program outside the Maven build | accepted | 2026-04-23 |

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and commit it with the code change (or open a pull request with it).
3. Set `status: accepted` when the change is committed to `main` (or merged), and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
