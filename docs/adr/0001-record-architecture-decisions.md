# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. The date above is the date this record was written.

## Context
The repo has notes at the root: `README.md`, `ARCHITECTURE.md` and `CLAUDE.md`. They describe the layout and commands. They do not record why the main choices were made. The framework, build tool and layout choices are visible only in the code and config. New work needs a place to record its choices.

## Decision
We record architecture decisions as numbered ADRs in the `docs/adr/` folder, in the Nygard format from adr.github.io.

## Alternatives Considered
### Alternative 1: Keep the decisions in the root ARCHITECTURE.md only
- **Pros**: one file, and it already exists.
- **Cons**: no numbers, dates or status. Old decisions get edited in place.
- **Why not**: the repo does not say (inferred).

### Alternative 2: Record decisions only in commit messages or chat
- **Pros**: no extra files.
- **Cons**: hard to find. Not reviewed with the code.
- **Why not**: the repo does not say (inferred).

## Consequences
### Positive
- Each decision has a number, a status and a date where known.
- Reviewers can see why the code looks the way it does.

### Negative
- More files to keep up to date.

### Risks
- An ADR can drift from the code if it is not updated in the same pull request.
