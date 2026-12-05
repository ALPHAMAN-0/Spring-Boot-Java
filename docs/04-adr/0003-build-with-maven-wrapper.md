---
status: accepted
date: 2026-04-23
decision-makers: project maintainers
---

# Build with the committed Maven wrapper

## Context and Problem Statement

The build is Maven, defined in `My First Spring Boot Project/pom.xml`. The repo commits the wrapper script `mvnw`, `mvnw.cmd` and `.mvn/wrapper/maven-wrapper.properties`. How should the build tool be provided to each machine?

## Decision Drivers

* Every machine should use the same Maven version
* No separate Maven install should be needed

## Considered Options

* The committed Maven wrapper (`mvnw`), which downloads Maven 3.9.14
* A Maven install on each machine, run with bare `mvn`
* Gradle

## Decision Outcome

Chosen option: "The committed Maven wrapper", because it fixes the Maven version for every machine and needs no separate Maven install. The root notes also say to use the wrapper and not a bare `mvn`.

### Consequences

* Good, because every machine uses the same Maven version.
* Good, because no separate Maven install is needed.
* Bad, because the first run downloads Maven, so it needs network access.

### Confirmation

`My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties` pins the distribution to `apache-maven-3.9.14`. `mvnw` and `mvnw.cmd` are tracked in git. The rule to use the wrapper is written in `CLAUDE.md` and `ARCHITECTURE.md` at the repo root.

## Pros and Cons of the Options

### A Maven install on each machine, run with bare `mvn`

* Good, because the wrapper does not download anything.
* Bad, because each machine can have a different Maven version.

### Gradle

* Good, because it is a different build tool with its own features (inferred).
* Bad, because no Gradle build file exists in the repo.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `My First Spring Boot Project/mvnw`, `My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties`, `My First Spring Boot Project/pom.xml`, `CLAUDE.md`, `ARCHITECTURE.md`. The first git evidence is the wrapper files, added on 2026-04-23. The original reasoning was not recorded; points marked (inferred) are reconstructed.

The wrapper downloads Maven from the URL in the properties file. A changed or compromised download would change the build tool. The wrapper's download URL is the only external source of the build tool.
