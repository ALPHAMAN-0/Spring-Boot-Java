# C4 Level 1: System Context, My First Spring Boot Project

This diagram shows the app as one box, the people who use it and the external system the build uses. It is for everyone. The scratch program in `Test/` is not shown, because it is not part of the running system.

```mermaid
flowchart TB
    client(["<b>Client</b><br/>[Person]<br/>Calls the Hello endpoint over HTTP"])
    dev(["<b>Developer</b><br/>[Person]<br/>Builds, tests and runs the app"])
    system["<b>My First Spring Boot Project</b><br/>[Software System]<br/>Returns a fixed greeting over HTTP"]
    central["<b>Maven Central</b><br/>[External System]<br/>Supplies Maven and library files"]

    client -->|"Sends GET request for Hello using<br/>[HTTP]"| system
    dev -->|"Builds, tests and runs using<br/>[Maven wrapper]"| system
    system -->|"Downloads Maven and libraries at build time using<br/>[HTTPS] (inferred)"| central

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class client,dev c4person
    class system c4system
    class central c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Client | Person | HTTP client (browser, curl or similar) | Calls the Hello endpoint |
| Developer | Person | Maven wrapper, shell | Builds, tests and runs the app |
| My First Spring Boot Project | Software system | Java 17, Spring Boot 4.0.5 | Returns a fixed greeting over HTTP |
| Maven Central | External system | Maven repository (inferred) | Supplies Maven and library files |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Client | My First Spring Boot Project | Sends GET request for Hello | HTTP |
| Developer | My First Spring Boot Project | Builds, tests and runs | Maven wrapper (`mvnw`) |
| My First Spring Boot Project | Maven Central | Downloads Maven and libraries at build time (inferred) | HTTPS |

**Evidence:** `My First Spring Boot Project/pom.xml`, `My First Spring Boot Project/.mvn/wrapper/maven-wrapper.properties`, `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java`
