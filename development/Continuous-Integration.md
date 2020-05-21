**ToDo:** add figure of CI pipeline -> use Figma

We use [GitHub Actions](https://github.com/features/actions) to automate our workflow and build a continuous integration (CI) pipeline. The main tools we use in our pipeline are:

- [Docker Hub](https://hub.docker.com/) to release the docker images
- [Heroku](https://www.heroku.com/) to deploy the services and run the docker containers
- [Sonarcloud](https://sonarcloud.io) to ensure the code quality

The following table gives a brief overview of the steps involved in the CI pipeline. 

| Topic                                                                 | Description                                                                               |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| [**Code Quality**](https://github.com/kwizapp/kwiz/wiki/Code-Quality) | Shows how we ensure a high level of code quality using linters, static analysis and more. |
| [**Build**](https://github.com/kwizapp/kwiz/wiki/Build)               | **TODO**                                                                                  |
| [**Testing**](https://github.com/kwizapp/kwiz/wiki/Testing)           | Shows how we use unit and end-to-end tests for new features.                              |
| [**Deployment**](https://github.com/kwizapp/kwiz/wiki/Deployment)     | Explains the different types of deployments.                                              |

Have a look at one of the GitHub Actions to see how the CI pipeline is configured (e.g., [ionic-app](https://github.com/kwizapp/ionic-app/blob/dev/.github/workflows/main.yml)).