GitHub Actions take a crucial role in the development of this project.
Finder project has a few GitHub Actions [workflows](https://github.com/alsosee/finder/tree/main/.github/workflows) that are used to automate the development process.

## [main.yml](https://github.com/alsosee/finder/blob/main/.github/workflows/main.yml)

This workflow is triggered on every push to the `main` branch.
It runs a few checks and tests to make sure that the code is working as expected.
Then it builds Docker image and pushes it to GitHub Container Registry.
That image is referenced in [action.yml](https://github.com/alsosee/finder/blob/main/action.yml) that defines custom GitHub Action.

Finally, it triggeres [deploy.yml](#deployyml) workflow.

## [deploy.yml](https://github.com/alsosee/finder/blob/main/.github/workflows/deploy.yml)

This workflow can be triggered manually or by `deploy` repository dispatch event.
It clones [info](https://github.com/alsosee/info) and [media](https://github.com/alsosee/media) repositories and runs `finder` GitHub Action to generate a static website.
Then it publishes the website to CloudFlare Pages.

## Pipeline

Along with other repositories, GitHub Actions form a pipleline:

```mermaid
graph TD
    F[finder/main] --deploy--> D[finder/deploy]
    F --indexx--> S[search/index]
    FS[finder/schema] --schema--> SS[search/schema]
    I[info/main] --deploy--> D
    I --indexx--> S
    M[media/main] --deploy--> D
    T[thumbnailer/main] --regenerate--> M
    D --> C([CloudFlare Pages])
    C -.pull.-> P[media/pull]
    P -.PR merge.-> M
```
