We use [GitHub Actions](https://github.com/features/actions) to automate our workflow and build a continuous integration (CI) pipeline.

![CI Pipeline](development/ci-pipeline.png)

After adding changes to the source code and checking them into [Git](https://git-scm.com/), the commits are pushed to GitHub. As soon as a pull request is opened the GitHub Action is triggered and the whole CI pipeline starts (only on PRs merging to the `dev` or `master` branch). First, quality checks are run, such as linting ([ESLint](https://eslint.org/)) and formatting ([Prettier](https://prettier.io/)) and using Sonarcloud to run different checks on the code ([Sonarcloud](https://sonarcloud.io)). Then, all tests are run and the docker image gets built and pushed to [Docker Hub](https://hub.docker.com/). Once the PR is merged, the application is released on the appropriate [Heroku](https://www.heroku.com/) deployment. Every step is only started if the previous one has succeeded.

The following table gives a brief overview of the steps involved in the CI pipeline. Read the respective sections to get detailed information about each step.

| Topic                                                                 | Description                                                                               |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| [**Code Quality**](https://github.com/kwizapp/kwiz/wiki/Code-Quality) | Shows how we ensure a high level of code quality using linters, static analysis and more. |
| [**Testing**](https://github.com/kwizapp/kwiz/wiki/Testing)           | Shows how we use unit and end-to-end tests for new features.                              |
| [**Build**](https://github.com/kwizapp/kwiz/wiki/Build)               | Describes how we package our application with Docker.                                                                                  |
| [**Deployment**](https://github.com/kwizapp/kwiz/wiki/Deployment)     | Explains the different types of deployments we use.                                              |

Have a look at one of the GitHub Actions to see how the CI pipeline is configured (e.g., [ionic-app](https://github.com/kwizapp/ionic-app/blob/dev/.github/workflows/main.yml)).