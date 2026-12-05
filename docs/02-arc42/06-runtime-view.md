# 6. Runtime view

The scenarios use the same names as the C4 diagrams: Developer, Client, Spring Boot App, MyClass.

## Scenario 1: Application start

The developer starts the app with the wrapper. The `main` method in `MyFirstSpringBootProjectApplication.java` calls `SpringApplication.run`, which starts the Spring context.

```mermaid
sequenceDiagram
    participant Dev as "Developer"
    participant App as "Spring Boot App"
    participant Ctx as "Spring context"
    Dev->>App: runs spring-boot:run through the wrapper
    App->>Ctx: SpringApplication.run(...)
    Ctx->>Ctx: scan components and load properties (inferred)
    Ctx-->>App: embedded server starts on default port (inferred)
```

Source: `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplication.java`.

## Scenario 2: GET request for Hello

A client sends GET to `Hello`. The embedded server passes the request to `MyClass.sayHello`, which returns the text `Hello Siam`.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Srv as "Spring Boot App"
    participant Ctrl as "MyClass"
    Client->>Srv: GET request for Hello
    Srv->>Ctrl: dispatch to sayHello (inferred)
    Ctrl-->>Srv: returns Hello Siam
    Srv-->>Client: text response Hello Siam
```

The method `sayHello` is in `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java`. It is mapped with `@GetMapping("Hello")`. The mapping value has no leading slash. Spring MVC matches it to the path `/Hello` (inferred).

## Scenario 3: Running the tests

The developer runs the test task through the wrapper. The context test `contextLoads` starts the Spring context and passes when it starts without error. Its body is empty.

```mermaid
sequenceDiagram
    participant Dev as "Developer"
    participant Mvn as "Maven Wrapper"
    participant Test as "MyFirstSpringBootProjectApplicationTests"
    Dev->>Mvn: runs test
    Mvn->>Test: run contextLoads
    Test-->>Mvn: pass or fail
    Mvn-->>Dev: test result
```

The test class is `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java`. This was not run during this documentation pass.

**Evidence:** `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/`, `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java`
