# Spring-Boot-Java documentation

This folder holds the documentation for the repository. It is Markdown, kept in the repo next to the code.

## What is where

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/](adr/README.md) | Architecture Decision Records (ADRs), with the index and a blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirements, design, code, tests and status |

Existing notes at the repo root were written before this set. They are not changed here:

- [README.md](../README.md)
- [ARCHITECTURE.md](../ARCHITECTURE.md)
- [CLAUDE.md](../CLAUDE.md)

## Docs as code

- Docs live in this repo, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- Docs change in the same pull request as the code they describe.
- A new architectural decision gets a new ADR in the [adr/](adr/README.md) folder. Never rewrite an accepted ADR. Supersede it with a new ADR and mark the old one as superseded.
- Every new requirement gets a row in the [RTM](requirements/traceability-matrix.md).
