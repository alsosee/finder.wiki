GitHub Actions take a crucial role in the development of this project.
Finder project has a few GitHub Actions [workflows](https://github.com/alsosee/finder/tree/main/.github/workflows) that are used to automate the development process.

Along with other repositories, GitHub Actions form a pipleline:

```mermaid
graph TD
    D[info/deploy] --> C([CloudFlare Pages])
    F[finder/main] --finder--> IF[info/finder]
    CG[finder/codegen] --finder--> IF
    IF --deploy--> D
    M[media/main] --deploy--> D
    T[thumbnailer/main] --regenerate--> M
    C -.pull.-> P[media/pull]
    P -.PR merge.-> M
```

