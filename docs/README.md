# Spring-Boot-Java: documentation

This repository is a learning project. Its main part is a small Maven Spring Boot web app (`My First Spring Boot Project`) that returns a fixed greeting over HTTP. A separate plain Java scratch program in `Test/` is not part of the Maven build. The main technology is Java 17 with Spring Boot 4.0.5.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code, test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or building it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files sit outside `docs/` and were written before this documentation set. They are not changed here.

- [README.md](../README.md): the repository README, with a short architecture diagram.
- [ARCHITECTURE.md](../ARCHITECTURE.md): an older architecture note with a directory map and entry points.
- [CLAUDE.md](../CLAUDE.md): project notes for build and layout rules (use the Maven wrapper; keep `Test/` out of the build).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `9f83c1c` | Whole repository. Moved from the earlier 2026-12-05 layout and checked against the code at this commit. |
