# C4 Deployment: how the app is built and run

This supplementary diagram shows where the app runs. The repo has no hosting files (no Dockerfile, CI workflow or cloud configuration), so only the local run is shown. Production hosting is unknown.

```mermaid
flowchart TB
    subgraph build ["Developer machine [Deployment node: mvnw clean package]"]
        jar["<b>Executable jar</b><br/>[Artifact: target/MyFirstSpringBootProject-0.0.1-SNAPSHOT.jar (inferred name)]<br/>The packaged app"]
    end
    subgraph run ["Developer machine [Deployment node: java -jar]"]
        appI["<b>Spring Boot App</b><br/>[Container: Java 17, Spring Boot 4.0.5]<br/>Serves the Hello endpoint on port 8080 (inferred)"]
    end
    jar -->|"Runs with<br/>[java -jar]"| appI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class appI c4container
    class jar c4artifact
    style build fill:none,stroke:#444444
    style run fill:none,stroke:#444444
```

Legend: the dashed box is the build artifact. The two solid boxes are deployment nodes on the same developer machine.

**Evidence:** `My First Spring Boot Project/pom.xml` (artifact ID, version and Spring Boot Maven plugin), `My First Spring Boot Project/mvnw`
