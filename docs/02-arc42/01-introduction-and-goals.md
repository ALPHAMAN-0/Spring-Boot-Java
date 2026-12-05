# 1. Introduction and goals

The repository is a learning project. It holds a first Spring Boot application, named "My First Spring Boot Project" in its `pom.xml`. The code and config show no business domain.

## Requirements overview

The app does these things. Each one has a row in the [RTM](../05-rtm/README.md).

- A GET request to the path `Hello` returns the fixed text `Hello Siam` (FR-01).
- The app starts as a Spring Boot web application with an embedded server (FR-02).
- A separate plain Java program in `Test/src/Main.java` prints `siam` (FR-03). It is outside the app.
- The application name is set in configuration (FR-04).
- The app is built, tested and run through the Maven wrapper (NFR-01).

## Quality goals (inferred)

The repo does not name quality goals. These three are inferred from its structure, in priority order:

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Maintainability | One class per role in the standard Spring Boot layout (inferred). The build is repeatable because the wrapper pins Maven 3.9.14 ([NFR-01](../05-rtm/README.md#non-functional-requirements)). |
| 2 | Reliability | A test checks that the Spring context starts ([NFR-03](../05-rtm/README.md#non-functional-requirements)). This is inferred as the intent of the test. |
| 3 | Portability | The wrapper has a Windows script (`mvnw.cmd`) and a Unix script (`mvnw`) with the same pinned Maven (inferred motivation). |

See [10 Quality requirements](10-quality-requirements.md).

## Stakeholders (inferred)

The repo names no stakeholders. These roles are inferred.

| Role | Expectation |
|------|-------------|
| Maintainer | Keeps the project building, documented and easy to learn from |
| Developer | Clones the repo, builds, runs and extends the app |
| Reviewer | Checks that code and docs change together |
