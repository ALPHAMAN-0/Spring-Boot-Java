# 11. Risks and technical debt

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | The endpoint response is not tested. The only test checks that the context loads. | `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java` | Add a web test that sends a GET request for Hello and checks the body. |
| R-02 | The greeting text is fixed in code. | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` | Read the name from configuration (inferred fix). |
| R-03 | The controller class name `MyClass` does not say what it does. | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` | Rename it to a name that states its role, for example a hello controller (inferred fix). |
| R-04 | The root notes show an edge from the bootstrap class to the configuration file. The code has no such link. Spring loads properties on its own. | Mermaid diagrams in `README.md` and `ARCHITECTURE.md` at the repo root | Correct the diagrams, or accept them as a simplified view. |
| R-05 | The `Test/` program has no build file and no tests. It is outside the Maven build. | `Test/src/Main.java`, `ARCHITECTURE.md` at the repo root | Delete it when it is no longer needed, or give it its own build file. |
| R-06 | The framework version is pinned to 4.0.5. Newer patch releases were not checked, because there was no network access in this pass. | `My First Spring Boot Project/pom.xml` | Check for updates in a regular dependency review. |
| R-07 | The repo has no CI workflow, security setup or hosting configuration (inferred risk). | Repo file list | Add CI and a security review before any public deployment. |
| R-08 | Ignore rules are split. The root `.gitignore` lists only `node_modules`. The Maven project has its own `.gitignore`, and `Test/` has a separate one. | `.gitignore`, `My First Spring Boot Project/.gitignore`, `Test/.gitignore` | Check that `Test/.gitignore` covers the IDE files in `Test/.idea`. |
