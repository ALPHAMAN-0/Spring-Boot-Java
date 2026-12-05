# 11. Risks and technical debt

Highest priority first.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | The Hello response is not tested. The only test checks that the context loads. | `My First Spring Boot Project/src/test/java/com/example/myfirstspringbootproject/MyFirstSpringBootProjectApplicationTests.java` | A change to the endpoint could break the response without any test failing. | Add a web test that sends GET `Hello` and checks the body. |
| R-02 | Repository history holds a commit that removed injected files. Commit `890202b` (2026-11-01, "remove injected malware") deleted 20 files: VS Code task and settings files and font assets. They are not in the current tree but remain in history. | `git log` for commit `890202b` | The origin of the injection is not recorded in the repo. A clone made from older history could carry the files back. | Review the deleted files in commit `890202b` before reusing any older clone. Check that the current tree is clean (`git ls-files`) after each clone. |
| R-03 | IDE files are tracked. `Test/.idea/` and `Test/Test.iml` are in git, and `Test/.gitignore` has no rule for `.idea` or `*.iml`. | `Test/.gitignore`, `Test/.idea/`, `Test/Test.iml` | IDE settings are shared and can drift; ignore rules are split across folders. | Add the IDE rules to `Test/.gitignore` and remove the files from the index (owner decision). |
| R-04 | The greeting text is fixed in code. | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` | Changing the text needs a code change and a rebuild. | Read the name from configuration (inferred fix). |
| R-05 | The root notes show an edge from the bootstrap class to the configuration file. The code has no such link. Spring loads properties on its own. | Mermaid diagrams in `README.md` and `ARCHITECTURE.md` at the repo root | The notes give a wrong picture of the wiring. | Correct the diagrams in the root notes, or accept them as a simplified view. |
| R-06 | The `Test/` program has no build file and no tests. It is outside the Maven build. | `Test/src/Main.java`, `ARCHITECTURE.md` at the repo root | The program can drift unnoticed or be taken for part of the app. | Delete it when it is no longer needed, or give it its own build file. |
| R-07 | The framework version is pinned to 4.0.5. Newer patch releases were not checked in this pass. | `My First Spring Boot Project/pom.xml` | Fixes in later releases may be missed. | Check for updates in a regular dependency review. |
| R-08 | The repo has no CI workflow, security setup or hosting configuration (inferred risk). | Repo file list | No automatic build or test runs on a change. | Add a CI build with tests before any deployment. |
| R-09 | The class name `MyClass` does not say what it does. | `My First Spring Boot Project/src/main/java/com/example/myfirstspringbootproject/MyClass.java` | Harder to find the endpoint from its name. | Rename it to a name that states its role, for example a hello controller (inferred fix). |

**Evidence:** `git log --oneline`, `Test/.gitignore`, `My First Spring Boot Project/pom.xml`, `My First Spring Boot Project/src/`
