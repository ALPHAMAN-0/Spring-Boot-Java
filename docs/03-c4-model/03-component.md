# C4 Level 3: Component, inside the Spring Boot App

This diagram zooms into the Spring Boot App container. It shows its main code and the one test that starts it. It is for developers.

## Spring Boot App

```mermaid
flowchart TB
    client(["<b>Client</b><br/>[Person]"])
    subgraph appBoundary ["Spring Boot App [Container: Java 17, Spring Boot 4.0.5]"]
        boot["<b>MyFirstSpringBootProjectApplication</b><br/>[Component: Spring Boot bootstrap class]<br/>Starts the Spring context from main"]
        hello["<b>MyClass</b><br/>[Component: Spring MVC REST controller]<br/>Serves GET Hello with the fixed text"]
        props["<b>application.properties</b><br/>[Component: Properties file]<br/>Sets spring.application.name"]
        test["<b>MyFirstSpringBootProjectApplicationTests</b><br/>[Component: JUnit 5 test]<br/>Checks that the context loads"]
    end

    client -->|"Sends GET Hello using<br/>[HTTP]"| hello
    boot -->|"Registers components by package scan<br/>[Spring] (inferred)"| hello
    test -->|"Starts the Spring context of<br/>[Spring Boot Test]"| boot

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class client c4person
    class boot,hello,props,test c4component
    style appBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

`application.properties` has no arrows: Spring Boot reads it at startup, and the code has no direct link to it.

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| MyFirstSpringBootProjectApplication | Component | Spring Boot bootstrap class | Starts the Spring context from `main` | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplication.java` |
| MyClass | Component | Spring MVC REST controller | Serves GET `Hello` with the fixed text | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` |
| application.properties | Component | Properties file | Sets `spring.application.name` | `My First Spring Boot Project/src/main/resources/application.properties` |
| MyFirstSpringBootProjectApplicationTests | Component (test) | JUnit 5, Spring Boot Test | Checks that the context loads | `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Client | MyClass | Sends GET Hello | HTTP |
| MyFirstSpringBootProjectApplication | MyClass | Registers the controller by package scan (inferred) | Spring |
| MyFirstSpringBootProjectApplicationTests | MyFirstSpringBootProjectApplication | Starts the Spring context of | Spring Boot Test |

## Maven Wrapper

No component diagram for Maven Wrapper: it is one script with no internal parts of its own.

**Evidence:** `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/`, `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/`, `My First Spring Boot Project/src/main/resources/application.properties`
