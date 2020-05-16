## GitHub Actions
The newly introduced GitHub actions are used to build, format/lint, test and deploy our micro-services to Heroku.

The detailed action scripts can be found within the root folder of the respective repositories (`.github/workflows`).

## Heroku
All our micro-services are continuously deployed to Heroku. 

**Note:** only changes (PRs) to the main branches of the projects will trigger a deployment (either `dev` or `master`).

[metadata-service](https://kwiz-metadata-service.herokuapp.com/)

[poster-service](https://kwiz-poster-service.herokuapp.com/)

[nest-api](https://kwiz-nest-api.herokuapp.com/graphql)

[ionic-app](https://kwiz-ionic-app.herokuapp.com/home)