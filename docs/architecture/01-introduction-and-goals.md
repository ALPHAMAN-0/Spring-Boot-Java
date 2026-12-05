# 1. Introduction and goals

## Purpose

The repository is a learning project. It holds a first Spring Boot application, named My First Spring Boot Project in its `pom.xml`. The code and config show no business domain.

## Key features

- A GET request to the path Hello returns the fixed text `Hello Siam`.
- The app starts as a Spring Boot application with an embedded web server.
- The app builds, tests and runs through the Maven wrapper.
- A separate plain Java program in `Test/src/Main.java` prints `siam`.

## Quality goals (inferred)

The repo does not name quality goals. These three are inferred from its structure:

1. Simple structure: one class per role, in the standard Spring Boot layout (inferred).
2. Reproducible build: the Maven wrapper pins the Maven version.
3. Working startup: a test checks that the Spring context loads.

See [10 Quality requirements](10-quality-requirements.md).

## Stakeholders (inferred)

The repo names no stakeholders. These roles are inferred.

| Role | Interest |
|------|----------|
| Repository owner and author | Learning Spring Boot and keeping the project working |
| Developers who clone the repo | Building, running and extending the app |
| Reviewers of changes | Keeping docs and code in step |
