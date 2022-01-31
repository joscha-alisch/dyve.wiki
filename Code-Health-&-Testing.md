As part of the [Release Process](https://github.com/joscha-alisch/dyve/wiki/Release-Process), we run all tests and publish the results to [codecov.io](https://codecov.io/gh/joscha-alisch/dyve). We aim to have always >80% test coverage. For this purpose the tests are also run on pull requests and the code coverage delta is automatically posted as a comment in the PR.

Additionally, we run the GitHub CodeQL analysis on the code regularly and on every push to catch code smells and security issues.

Dependency updates are automatically opened as pull requests by dependabot.