# 7. Deployment view

## How it is built and run

All Maven commands run from the folder `My First Spring Boot Project`, which holds `pom.xml`.

| Step | Command | Result |
|------|---------|--------|
| Run in development | mvnw spring-boot:run (see the code block below) | Starts the app from the sources |
| Test | mvnw test | Runs the JUnit test class |
| Package | mvnw clean package | Builds an executable jar in the default Maven output folder (inferred) |
| Run the jar | java -jar, then the jar file | Runs the packaged app |

```bash
cd "My First Spring Boot Project"
./mvnw spring-boot:run
./mvnw test
./mvnw clean package
java -jar target/<name>.jar
```

The commands above were not run during this documentation pass.

```mermaid
flowchart LR
    src["Sources in the Maven project"] -->|"mvnw clean package"| jar["Executable jar"]
    jar -->|"java -jar"| run["Running app on default port 8080 (inferred)"]
```

## Hosting

Not applicable: the repo has no Dockerfile, CI workflow or hosting configuration.

## Environment variables

The code reads no environment variables itself. The only configuration key set is `spring.application.name` in `My First Spring Boot Project/src/main/resources/application.properties`.

Spring Boot reads standard overrides from the environment (inferred). For example, `SERVER_PORT` would set the port.

## Not deployed

The `Test/` folder is not built or deployed by any file in the repo.
