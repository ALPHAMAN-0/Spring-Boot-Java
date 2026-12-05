# 8. Crosscutting concepts

| Concept | How it is handled | Evidence |
|---------|-------------------|----------|
| Configuration | One properties file. It sets only `spring.application.name`. | `My First Spring Boot Project/src/main/resources/application.properties` |
| Dependency injection | Spring finds and creates the controller bean by component scanning (inferred) | Annotations in `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` |
| Web and HTTP | Spring Web MVC. The endpoint returns a plain `String` as the body. | `spring-boot-starter-webmvc` in `My First Spring Boot Project/pom.xml` |
| Testing | JUnit 5 through the Spring Boot test starter. One context test. | `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java` |
| Error handling | Not applicable: no custom handling. Spring Boot default error responses apply (inferred). | No error code in the project |
| Logging | Not applicable: no logging code. Spring Boot default logging applies (inferred). | No logging code in the project |
| Validation | Not applicable: the endpoint takes no input. | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` |
| Security and authentication | Not applicable: no security dependency. The endpoint is open (inferred from `pom.xml`). | `My First Spring Boot Project/pom.xml` |
| Persistence | Not applicable: no database dependency or configuration. | `My First Spring Boot Project/pom.xml` |
| Internationalisation | Not applicable: the text is fixed English. | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` |
| Console output | The scratch program prints with `System.out.println`. | `Test/src/Main.java` |
