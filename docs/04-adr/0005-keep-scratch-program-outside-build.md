---
status: accepted
date: 2026-04-23
decision-makers: project maintainers
---

# Keep the scratch Java program outside the Maven build

## Context and Problem Statement

The `Test/` folder holds a plain Java program, `Test/src/Main.java`. It has no package and no build file. It has IntelliJ module files (`Test/Test.iml` and `Test/.idea/`). It prints `siam`. Should it be part of the Maven build?

## Decision Drivers

* The Maven app build should stay small and clean
* The program is a scratch area, not part of the app

## Considered Options

* Keep `Test/` as a standalone scratch project, outside the Maven build
* Move the program into the Maven project
* Delete the program

## Decision Outcome

Chosen option: "Keep `Test/` as a standalone scratch project, outside the Maven build", because the program has no package or build file, and the root notes ask to keep it apart.

### Consequences

* Good, because the app build stays small and clean.
* Bad, because the scratch code has no tests or build file, and is easy to forget.

### Confirmation

No Maven file lists `Test/`. `My First Spring Boot Project/pom.xml` is the only Maven build file, and it refers to no path under `Test/`. The root notes `CLAUDE.md` and `ARCHITECTURE.md` state the rule.

## Pros and Cons of the Options

### Move the program into the Maven project

* Good, because it would be built and could be tested with the app.
* Bad, because it has no package, and the root notes say not to do this.

### Delete the program

* Good, because there is less code to keep.
* Bad, because the root notes describe it as a scratch area (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Test/src/Main.java`, `Test/Test.iml`, `CLAUDE.md`, `ARCHITECTURE.md`. The first git evidence is `Test/src/Main.java`, added on 2026-04-23. The rule to keep it out of the build is written in the root notes, added on 2026-09-06. The original reasoning was not recorded; points marked (inferred) are reconstructed. Risk: someone may take the scratch program for part of the app (see [R-06](../02-arc42/11-risks-and-technical-debt.md)).
