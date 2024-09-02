GitHub Actions take a crucial role in the development of this project.
Finder project has a few GitHub Actions [workflows](https://github.com/alsosee/finder/tree/main/.github/workflows) that are used to automate the development process.

Along with other repositories, GitHub Actions form a pipleline:

```mermaid
graph TD
    F[finder/main] --finder--> IF[info/finder]
    CG[finder/codegen] --finder--> IF
    IF --deploy--> D[info/deploy]
    D --> C([CloudFlare Pages])
    M[media/main] --deploy--> D
    C -.pull.-> P[media/pull]
    P -.PR merge.-> M

    F[finder/main] --finder--> RF[ru/finder]
    CG[finder/codegen] --finder--> RF
    RF --deploy--> RD[ru/deploy]
    RD --> RC([CloudFlare Pages ru])
    RM[media-ru/main] --deploy--> RD
    RC -.pull.-> RP[media-ru/pull]
    RP -.PR merge.-> RM

    T[thumbnailer/main] --regenerate--> M
    T[thumbnailer/main] --regenerate--> RM
```


