# 5. Building block view

## Level 1: the whole system

The whitebox of the system is in [C4 Level 2: Container](../03-c4-model/02-container.md). The system has one runnable container (the Spring Boot app) and one build tool (the Maven wrapper). The table lists the building blocks and their source paths.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Bootstrap class | Starts the Spring Boot app (`@SpringBootApplication` and `main`) | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplication.java` |
| REST controller (`MyClass`) | One GET endpoint that returns fixed text | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` |
| Configuration file | Spring properties; sets `spring.application.name` | `My First Spring Boot Project/src/main/resources/application.properties` |
| Context test | Checks that the Spring context loads (`contextLoads`) | `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java` |
| Build descriptor | Parent POM, dependencies and Spring Boot Maven plugin | `My First Spring Boot Project/pom.xml` |
| Maven wrapper | Runs the pinned Maven version | `My First Spring Boot Project/mvnw` |
| Scratch program (outside the build) | Prints `siam`; not part of the Maven build | `Test/src/Main.java` |

## Level 2: inside the Spring Boot app

The components are in [C4 Level 3: Component](../03-c4-model/03-component.md). The app has three components in its main code and one test.

| Component | Responsibility | Source path |
|-----------|----------------|-------------|
| `MyFirstSpringBootProjectApplication` | Bootstrap class; registers the components by scanning its package (inferred) | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplication.java` |
| `MyClass` | Serves GET `Hello` with the text `Hello Siam` | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` |
| `application.properties` | Configuration; sets `spring.application.name` | `My First Spring Boot Project/src/main/resources/application.properties` |

## Important interfaces

- **HTTP:** one endpoint, GET `Hello`, with a plain text response. No request input and no other endpoints.
- **Between components:** none beyond the component scan. `MyClass` has no dependencies on other classes.

**Evidence:** `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/`, `My First Spring Boot Project/pom.xml`, `Test/src/Main.java`
