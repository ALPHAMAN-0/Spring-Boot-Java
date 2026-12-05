# ADR-0005: Keep the scratch Java program outside the Maven build

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The `Test/` folder holds a plain Java program, `Test/src/Main.java`. It has no package and no build file. It has IntelliJ module files (`Test/Test.iml` and `Test/.idea`). It prints `siam`. The root `CLAUDE.md` and `ARCHITECTURE.md` say that `Test/` is a separate scratch project and must not be added to the Maven build.

## Decision
The `Test/` folder is a standalone scratch project. No Maven file lists it, and it is not part of the Maven build.

## Alternatives Considered
### Alternative 1: Move the program into the Maven project
- **Pros**: it would be built and could be tested with the app.
- **Cons**: it has no package, and the root notes say not to do this.
- **Why not**: the root notes say to keep it apart (`CLAUDE.md`).

### Alternative 2: Delete the program
- **Pros**: less code to keep.
- **Cons**: the notes describe it as a scratch area.
- **Why not**: the repo does not say (inferred).

## Consequences
### Positive
- The app build stays small and clean.

### Negative
- The scratch code has no tests or build file, and is easy to forget.

### Risks
- Someone may take the scratch program for part of the app. See [R-05](../architecture/11-risks-and-technical-debt.md).
