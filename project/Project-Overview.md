**TODOs**: 
* replace the mockups with real app screens
* wiki = description of process as well as a documentation of the project

![frontend mockups](https://user-images.githubusercontent.com/22471485/76832129-0bd9ea80-6829-11ea-8af1-ab222e4002aa.png)

The premise of our game, which we call _Kwiz_, is to answer movie-related questions based on movie posters (we use movie as a general term, which also includes series). After starting the game, players are shown a blurred image of a movie poster that increasingly unblurs over the course of a short time period.

As soon as players are ready to answer the question, they can tap the screen and are presented with a question related to the respective movie (e.g., “What is the name of the movie?”). The more seconds remain before tapping the screen, the more points users can collect with a correct answer. When guessing correctly, users can choose to double their points with a more challenging bonus question (e.g., “When was the movie released?”). Alternatively, users can collect their points and continue with the game until their lives have been depleted.

To incorporate exploration and learning, Kwiz presents users with a few key facts and trivia on a movie once the related questions have been completed. These facts include data from the main dataset (e.g., title and genre) as well as auxiliary data (e.g., movie posters).

## Repository Structure

We use separate repositories for the different microservices and combine them, alongside several auxiliary repositories, in an umbrella repository that is used for documentation, project planning, and files that need to be shared across all services (e.g., `docker-compose.yml`).

The structure of the umbrella repository can be broken down as follows:

- `ionic-app` contains the sources for the application frontend
- `kwiz-dotfiles` contains shared rulesets that make sure formatting and linting are consistent
- `kwiz-utils` contains library code that is used in more than one service (DRY)
- `kwizapp.github.io` contains the sources for <https://kwizapp.github.io>, our presentation deployment
- `metadata-service` contains the sources for the service managing movie metadata
- `nest-api` contains the sources for the GraphQL backend
- `poster-service` contains the sources for the service managing OMDB API requests
- `wiki` contains the documentation sources (the ones you are reading) in a `.md` format

| service | maintainability |
| ------- | --------------- |
| ionic-app | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_ionic-app&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_ionic-app) |
| nest-api | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_nest-api&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_nest-api) |
| metadata-service | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_metadata-service&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_metadata-service) |
| poster-service | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_poster-service&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_poster-service) |