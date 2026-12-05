# 7. Deployment view

The app runs only on a developer machine in the repo as it stands. The diagram is in [C4 deployment](../03-c4-model/05-deployment.md).

## How it is built and run

All Maven commands run from the folder `My First Spring Boot Project`, which holds `pom.xml`.

| Step | Command | Result |
|------|---------|--------|
| Run in development | `./mvnw spring-boot:run` | Starts the app from the sources |
| Test | `./mvnw test` | Runs the JUnit test class |
| Package | `./mvnw clean package` | Builds an executable jar in `target/` (inferred from the Spring Boot Maven plugin) |
| Run the jar | `java -jar target/MyFirstSpringBootProject-0.0.1-SNAPSHOT.jar` | Runs the packaged app (jar name inferred from `artifactId` and `version` in `pom.xml`) |

```bash
cd "My First Spring Boot Project"
./mvnw spring-boot:run
./mvnw test
./mvnw clean package
java -jar target/MyFirstSpringBootProject-0.0.1-SNAPSHOT.jar
```

The commands above were not run during this documentation pass.

## Hosting

Not applicable: the repo has no Dockerfile, CI workflow or hosting configuration.

## Environments

Only a local environment is visible: the developer machine, where the app runs on the embedded server, by default on port 8080 (inferred).

## Environment variables

The code reads no environment variables itself. The only configuration key set is `spring.application.name` in `My First Spring Boot Project/src/main/resources/application.properties`.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `SERVER_PORT` (inferred example) | Spring Boot's standard override for the server port, if set | No |

## Not deployed

The `Test/` folder is not built or deployed by any file in the repo.

**Evidence:** `My First Spring Boot Project/pom.xml`, `My First Spring Boot Project/mvnw`, `My First Spring Boot Project/src/main/resources/application.properties`
