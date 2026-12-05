# 6. Runtime view

## Scenario 1: Application start

```mermaid
sequenceDiagram
    participant Dev as "Developer"
    participant App as "Spring Boot app"
    participant Ctx as "Spring context"
    Dev->>App: run spring boot run through the wrapper
    App->>Ctx: SpringApplication.run(...)
    Ctx->>Ctx: scan components and load properties (inferred)
    Ctx-->>App: embedded server starts on default port (inferred)
```

The `main` method in `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplication.java` calls `SpringApplication.run`.

## Scenario 2: GET request for Hello

```mermaid
sequenceDiagram
    participant Client as "HTTP client"
    participant Srv as "Embedded server"
    participant Ctrl as "MyClass controller"
    Client->>Srv: GET request for Hello
    Srv->>Ctrl: dispatch to sayHello (inferred)
    Ctrl-->>Srv: returns Hello Siam
    Srv-->>Client: text response Hello Siam
```

The method `sayHello` is in `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java`. It is mapped with `@GetMapping("Hello")`. The mapping value has no leading slash. Spring MVC matches it to the path /Hello (inferred).

## Scenario 3: Running the tests

```mermaid
sequenceDiagram
    participant Dev as "Developer"
    participant Mvn as "Maven via wrapper"
    participant Test as "Context test"
    Dev->>Mvn: run test
    Mvn->>Test: run contextLoads
    Test-->>Mvn: pass or fail
    Mvn-->>Dev: test result
```

The test class is `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java`. Its `contextLoads` method is empty. It passes when the Spring context starts. This was not run during this documentation pass.
