Dyve is built via GitHub Actions.

The following pipelines are currently running:


### [Release Charts & Docs](https://github.com/joscha-alisch/dyve/actions/workflows/pages.yml)

Gets built on every push to branch main in docs or helm charts directories. It builds the documentation and the helm charts and publishes them on GitHub pages at https://joscha-alisch.github.io/dyve

### [Build Next](https://github.com/joscha-alisch/dyve/actions/workflows/build.yml)

Gets built on every push to branch main in the backend directories. Builds a snapshot of the dyve backend services as docker images under the `next` tag. Also the binaries are published on a GitHub prerelease called "next".
Additionally, tests are run and the coverage report is published to codecov.io.

### [Build Frontend Next](https://github.com/joscha-alisch/dyve/actions/workflows/build-frontend.yml)
Gets built on every push to branch main in the frontend directory. Builds a snapshot of the dyve frontend as a docker image under the `next` tag.

### [CodeQL](https://github.com/joscha-alisch/dyve/actions/workflows/code-ql.yml)

Gets built on every push and on a timer. Runs CodeQL code analysis on the repository.

### [Release](https://github.com/joscha-alisch/dyve/actions/workflows/release.yml)

Is triggered whenever a new version tag is pushed to the repo. Builds the complete project and releases it under the version but in GitHub releases, as well as as docker images.


