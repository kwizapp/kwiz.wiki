- **!TODO!** [PLACEHOLDER - take screenshots of app and place them into Figma (3-5 screens next to each other), then create one image and place it here]

The premise of our game, which we call _Kwiz_, is to answer movie-related questions based on movie posters (we use movie as a general term, which also includes series). After starting the game, players are shown a blurred image of a movie poster that increasingly unblurs over the course of a short time period.

As soon as players are ready to answer the question, they can tap the screen and are presented with a question related to the respective movie (e.g., “What is the name of the movie?”). The more seconds remain before tapping the screen, the more points users can collect with a correct answer. When guessing correctly, users can choose to double their points with a more challenging bonus question (e.g., “When was the movie released?”). Alternatively, users can collect their points and continue with the game until their lives have been depleted.

To incorporate exploration and learning, Kwiz presents users with a few key facts and trivia on a movie once the related questions have been completed. These facts include data from the main dataset (e.g., title and genre) as well as auxiliary data (e.g., movie posters).

# Documentation

This wiki describes the project (`Kwiz`) that we ([Alex Scheitlin](https://github.com/alexscheitlin), [Roland Schläfli](https://github.com/rschlaefli), and [Nik Zaugg](https://github.com/nikzaugg/)) have worked on as part of our course on `Advanced Software Engineering` at the `University of Zurich`.

## Repositories

We use separate repositories for the different microservices and combine them, alongside several auxiliary repositories, in an umbrella repository that is used for documentation, project planning, and files that need to be shared across all services (e.g., `docker-compose.yml`).

The structure of the umbrella repository can be broken down as follows:

| Repository                                                            | Description                                                                       | Quality                                                                                                                                                                                         |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [**ionic-app**](https://github.com/kwizapp/ionic-app)                 | contains the sources for the application frontend                                 | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_ionic-app&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_ionic-app)               |
| [**nest-api**](https://github.com/kwizapp/nest-api)                   | contains the sources for the GraphQL backend                                      | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_nest-api&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_nest-api)                 |
| [**metadata-service**](https://github.com/kwizapp/metadata-service)   | contains the sources for the service managing movie metadata                      | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_metadata-service&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_metadata-service) |
| [**poster-service**](https://github.com/kwizapp/poster-service)       | contains the sources for the service managing OMDB API requests                   | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_poster-service&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_poster-service)     |
| [**kwiz-dotfiles**](https://github.com/kwizapp/kwiz-dotfiles)         | contains shared rulesets that make sure formatting and linting are consistent     |                                                                                                                                                                                                 |
| [**kwiz-utils**](https://github.com/kwizapp/kwiz-utils)               | contains library code that is used in more than one service (DRY)                 |                                                                                                                                                                                                 |
| [**kwizapp.github.io**](https://github.com/kwizapp/kwizapp.github.io) | contains the sources for <https://kwizapp.github.io>, our presentation deployment |                                                                                                                                                                                                 |
| [**wiki**](https://github.com/kwizapp/kwiz/wiki)                      | contains the documentation sources (the ones you are reading) in a `.md` format   |                                                                                                                                                                                                 |

## What you can find here

The following provides a short overview of our documentation structure:

| Topic                                                                           | Description                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [**Project Overview**](https://github.com/kwizapp/kwiz/wiki)                    | Introduces our project and the datasets we have used to develop it, as well as the issues we still have on our roadmap.                                                                                                                        |
| [**Architecture**](https://github.com/kwizapp/kwiz/wiki/Architecture)           | Describes the architecture of our microservice application and how we integrate everything into a single service.                                                                                                                              |
| [**Development**](https://github.com/kwizapp/kwiz/wiki/Development)             | Introduces and motivates the development and devops practices (as taught in the course) that we have applied to our project by means of automated systems, tooling, and workflows.                                                             |
| [**Reference**](https://github.com/kwizapp/kwiz/wiki/Reference)                 | Provides an overview of all the APIs that we have developed for the purposes of our application.                                                                                                                                               |
| [**Contributions**](https://github.com/kwizapp/kwiz/wiki/Contributions)         | Introduces the guidelines that we have developed and tried to follow while collaborating on the Kwiz project. These are also the guidelines that we would suggest any further contributors follow, if this were an active open source project. |
| [**Further Resources**](https://github.com/kwizapp/kwiz/wiki/Further-Resources) | Lists some important auxiliary resources (e.g., the course website).                                                                                                                                                                           |


