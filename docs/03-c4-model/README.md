# C4 model

The C4 model (https://c4model.com) shows the architecture as maps at different zoom levels.
Each level answers a different question for a different reader. The diagrams here are the
single source: the [arc42 pages](../02-arc42/README.md) link to them instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The repo as one system, its users and the external libraries it uses | Everyone |
| 2 | [Container](02-container.md) | The two programs, the image file they can write, and the libraries they call | Technical people |
| 3 | [Component](03-component.md) | The main parts inside each program | Developers |
| 4 | [Code](04-code.md) | Only where it helps. Not applicable here | Developers |
| + | [Deployment](05-deployment.md) | How the programs are built and run on a desktop | Developers, operators |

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

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, plus the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. At most about 15 to 20 elements per diagram.
5. Same names everywhere: in all levels, in arc42, in the ADRs and in the RTM. The names are
   fixed in the [Level 1 page](01-system-context.md): Learner, Maintainer, OpenGL Scene Demos,
   Background Prototype, Desert Scene, PPM Image File, OpenGL Library, GLUT Library.
6. Only what exists. Every element and arrow is backed by code, a build file or a README.

**Evidence:** `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`,
`Background/Makefile`, `Running version/README.md`
