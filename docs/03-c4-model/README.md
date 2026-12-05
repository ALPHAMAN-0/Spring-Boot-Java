# C4 model: architecture diagrams

The C4 model (see [c4model.com](https://c4model.com)) shows the architecture as maps at different zoom levels. Each level answers a different question. The diagrams are the single source: arc42 links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The runnable parts (the Spring Boot app, the Maven wrapper) and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the Spring Boot app | Developers |
| 4 | [Code](04-code.md) | Classes or entities of one component. Not applicable here. | Developers, only where it helps |
| + | [Deployment](05-deployment.md) | Where the app runs: the developer machine, with the build artifact | Developers, operators |

A "container" in C4 is anything that runs or stores data separately. It is not the same as a Docker container.

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, plus the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. At most about 15 to 20 elements per diagram.
5. Same names everywhere: in all levels, in arc42, in the ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code or config. Platform behaviour that the code does not call directly is not drawn.

**Names used on every page:** Client, Developer (people); My First Spring Boot Project (software system); Spring Boot App, Maven Wrapper (containers); MyFirstSpringBootProjectApplication, MyClass, application.properties, MyFirstSpringBootProjectApplicationTests (components); Maven Central (external system).

**Evidence:** `My First Spring Boot Project/pom.xml`, `My First Spring Boot Project/src/`, `My First Spring Boot Project/mvnw`
