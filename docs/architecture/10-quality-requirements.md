# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    q["Quality"] --> b["Buildability"]
    q --> r["Runtime"]
    q --> m["Maintainability"]
    b --> b1["Build with wrapper and pinned Maven"]
    r --> r1["Endpoint returns the fixed text"]
    r --> r2["Application context starts"]
    m --> m1["Small, standard layout"]
    m --> m2["Scratch code kept apart from build"]
```

## Quality scenarios

| ID | Quality | Scenario | Expected result | Measured |
|----|---------|----------|-----------------|----------|
| QS-01 | Buildability | A developer with Java 17 runs the wrapper build on a clean machine. | The wrapper fetches Maven 3.9.14 and the build succeeds. | No (not run) |
| QS-02 | Runtime | The application starts with its default configuration. | The Spring context loads and the context test passes. | No (not run) |
| QS-03 | Functionality | A client sends a GET request for Hello. | Response body `Hello Siam`. | No (no test) |

No numeric targets such as response time or uptime are set in the repo. Not applicable: there is no performance target to document.
