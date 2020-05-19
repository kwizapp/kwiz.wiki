## Code Documentation
**TODO**
- [ ] how we documented the source code
  - [ ] e.g., styleguidist for `ionic-app`
  - [ ] Typescript -> JSDoc class header comments
  - [ ] add example code block
  - [ ] mention that we use templates for issues / PRs etc to show that we always require tests, docu etc

## Linting

We apply appropriate ESLint rules across our projects...

## Code Style / Formatting

All code is formatted using Prettier to ensure consistency...

## Static Analysis

To ensure good code quality, we use the Sonarcloud platform to run static analysis on our code.

| service | maintainability |
| ------- | --------------- |
| ionic-app | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_ionic-app&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_ionic-app) |
| nest-api | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_nest-api&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_nest-api) |
| metadata-service | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_metadata-service&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_metadata-service) |
| poster-service | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_poster-service&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_poster-service) |

## Consistency

To ensure consistency of linting and formatting rules across repositories, we have created an auxiliary [repository](https://github.com/kwizapp/kwiz-dotfiles) with packages that contain configurations that we can reuse across the entire organization. See the [packages](https://github.com/kwizapp/kwiz-dotfiles/packages) for more information.
