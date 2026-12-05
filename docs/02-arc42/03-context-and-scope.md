# 3. Context and scope

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Client (browser, curl or similar HTTP caller) | GET request to the path `Hello` | Text response `Hello Siam` |
| Developer | Maven wrapper commands | Running app, test results, executable jar |
| Maven Central (inferred) | Requests for libraries and the Maven distribution | Library files and Maven |

## Technical context

The diagram is in [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| HTTP to the embedded server | HTTP, text response | Default port 8080 (inferred: no port is set in configuration) |
| Build to Maven Central | HTTPS | Used by the wrapper and dependency resolution (inferred) |

The app reads no endpoint addresses from environment variables.

## Scope

- **Inside:** the Spring Boot app in `My First Spring Boot Project/`, its build through the Maven wrapper, and its one endpoint.
- **Outside:** the `Test/` scratch program, which is not built or run by the app. Any database, queue or external API, because none is used.

**Evidence:** `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java`, `My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties`, `Test/src/Main.java`
