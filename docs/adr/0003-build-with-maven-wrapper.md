# ADR-0003: Build with the committed Maven wrapper

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The build is Maven, defined in `My First Spring Boot Project/pom.xml`. The repo commits the wrapper script `mvnw`, `mvnw.cmd` and `My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties`. The properties file pins the distribution to Maven 3.9.14. The root `CLAUDE.md` and `ARCHITECTURE.md` say to use the wrapper and not a bare `mvn`.

## Decision
We build, test and run the app through the committed Maven wrapper. The wrapper downloads Maven 3.9.14.

## Alternatives Considered
### Alternative 1: A Maven install on each machine, run with bare mvn
- **Pros**: no download step by the wrapper.
- **Cons**: each machine can have a different Maven version.
- **Why not**: the root notes say to use the wrapper (`CLAUDE.md`).

### Alternative 2: Gradle
- **Pros**: a different build tool with its own features (inferred).
- **Cons**: no Gradle build file exists in the repo.
- **Why not**: the repo does not say (inferred).

## Consequences
### Positive
- Every machine uses the same Maven version.
- No separate Maven install is needed.

### Negative
- The first run downloads Maven, so it needs network access.

### Risks
- The wrapper downloads from the URL in the properties file. A changed or compromised download would change the build tool.
