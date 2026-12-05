# 3. Context and scope

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| HTTP client (browser, curl or similar) | GET request to the path Hello | Text response `Hello Siam` |
| Developer | Maven wrapper commands | Running app, test results, executable jar |
| Maven repositories (inferred) | Requests for libraries and the Maven distribution | Library files and Maven |

## Technical context

```mermaid
flowchart LR
    client["HTTP client"] -->|"GET request for Hello"| app["Spring Boot app"]
    dev["Developer"] -->|"runs wrapper commands"| build["Maven build via wrapper"]
    build -->|"produces and runs"| app
    repo["Maven repositories (inferred)"] -->|"libraries and Maven download"| build
```

| Channel | Protocol | Notes |
|---------|----------|-------|
| HTTP to the embedded server | HTTP | Default port 8080 (inferred: no port is set in configuration) |
| Build to Maven repositories | HTTPS | Used by the wrapper and dependency resolution (inferred) |

## Scope

The running system is the Spring Boot app only. The `Test/` program is outside the scope of the running system.
