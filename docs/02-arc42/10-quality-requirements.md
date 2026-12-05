# 10. Quality requirements

The quality goals are in [§1](01-introduction-and-goals.md). The requirement IDs below are in the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
    q["Quality"] --> m["Maintainability"]
    q --> r["Reliability"]
    q --> p["Portability"]
    q --> f["Functional suitability"]
    m --> qs1["QS-01"]
    p --> qs2["QS-02"]
    r --> qs3["QS-03"]
    f --> qs4["QS-04"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Maintainability | Source: a developer. Stimulus: runs the build with Java 17 on a clean machine. Response: the wrapper fetches Maven 3.9.14 and the build succeeds. | Target not defined (not run) | NFR-01 |
| QS-02 | Portability | Source: a developer on Windows or Unix. Stimulus: runs `mvnw.cmd` or `mvnw`. Response: both use the same pinned Maven version. | Target not defined (not run) | NFR-01 |
| QS-03 | Reliability | Source: a developer. Stimulus: runs the test task with the default configuration. Response: the Spring context loads and `contextLoads` passes. | Automated test exists; not run in this pass | NFR-03 |
| QS-04 | Functional suitability | Source: a client. Stimulus: sends GET `Hello`. Response: body `Hello Siam`. | No automated test (see [R-01](11-risks-and-technical-debt.md)) | FR-01 |

No numeric targets such as response time or uptime are set in the repo. Not applicable: there is no performance or availability target to document.

**Evidence:** `My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties`, `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java`, `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java`
