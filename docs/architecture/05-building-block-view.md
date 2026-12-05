# 5. Building block view

## Level 1

```mermaid
flowchart TD
    subgraph app ["Maven project: My First Spring Boot Project"]
        boot["Bootstrap class"]
        ctrl["REST controller"]
        cfg["Configuration file"]
        test["Context test"]
    end
    scratch["Scratch program in Test folder"]
    boot -->|"component scan (inferred)"| ctrl
    boot -->|"loads properties (inferred)"| cfg
    test -->|"starts context of"| boot
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Bootstrap class | Starts the Spring Boot app (`@SpringBootApplication` and `main`) | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplication.java` |
| REST controller | One GET endpoint that returns fixed text | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` |
| Configuration file | Spring properties; sets `spring.application.name` | `My First Spring Boot Project/src/main/resources/application.properties` |
| Context test | Checks that the Spring context loads (`contextLoads`) | `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java` |
| Build descriptor | Parent POM, dependencies and Spring Boot Maven plugin | `My First Spring Boot Project/pom.xml` |
| Maven wrapper | Runs the pinned Maven version | `My First Spring Boot Project/mvnw` |
| Scratch program | Prints `siam`; not part of the Maven build | `Test/src/Main.java` |

## Level 2

Not applicable: the app has one bootstrap class and one controller. A level 2 view would repeat the level 1 table.
