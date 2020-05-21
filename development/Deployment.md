All micro-services are automatically deployed to Heroku as a last step of the continous integration pipeline. A new deployment will be triggered every time a pull request to one of the two main branches is made (either to `dev` or `master`).

## Deployment Steps

Each deployment consists of the following steps:

- Pulling the latest docker image from Docker Hub
- Build the docker image
- Push the docker image to Heroku
- Release the new version on Heroku

## Deployment Types

Further there are two different types of deployments:

**Staging Deployments**

PRs to the `dev` branch trigger a staging deployment to the following heroku applications:

| Service            | URL                                                |
| ------------------ | -------------------------------------------------- |
| `metadata-service` | https://kwiz-metadata-service-stage.herokuapp.com  |
| `poster-service`   | https://kwiz-poster-service-stage.herokuapp.com    |
| `nest-api`         | https://kwiz-nest-api-stage.herokuapp.com/graphql  |
| `ionic-app`        | https://kwiz-ionic-app-stage.herokuapp.com         |

**Production Deployments**

PRs to the `master` branch trigger a staging deployment to the following heroku applications:

| Service            | URL                                         |
| ------------------ | ------------------------------------------- |
| `metadata-service` | https://kwiz-metadata-service.herokuapp.com |
| `poster-service`   | https://kwiz-poster-service.herokuapp.com   |
| `nest-api`         | https://kwiz-nest-api.herokuapp.com/graphql |
| `ionic-app`        | https://kwiz-ionic-app.herokuapp.com        |

The production application is also available on https://kwizapp.github.io to demo the mobile app.

_Note that [heroku dynos go to sleep after one hour of inactivity](https://blog.heroku.com/app_sleeping_on_heroku) and need some time to wake up after the first request._
