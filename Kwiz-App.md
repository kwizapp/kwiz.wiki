Welcome to the Kwiz wiki!

**TODO**: add nice project images

- [ ] merge this page with the Project OVerview Page
- [ ] add repository structure from 'Version Control' 

This wiki describes the project (`Kwiz`) that we ([Alex Scheitlin](https://github.com/alexscheitlin), [Roland Schläfli](https://github.com/rschlaefli), and [Nik Zaugg](https://github.com/nikzaugg/)) have worked on as part of our course on `Advanced Software Engineering` at the `University of Zurich`.

The following provides a short overview of our documentation structure:

**Project Overview**

> Introduces our project and the datasets we have used to develop it, as well as the issues we still have on our roadmap.

**Architecture**

> Describes the architecture of our microservice application and how we integrate everything into a single service.

**Development**

> Introduces and motivates the development and devops practices (as taught in the course) that we have applied to our project by means of automated systems, tooling, and workflows.

**API Reference**

> Provides an overview of all the APIs that we have developed for the purposes of our application.

**Contributions**

> Introduces the guidelines that we have developed and tried to follow while collaborating on the Kwiz project. These are also the guidelines that we would suggest any further contributors follow, if this were an active open source project.

**Further Resources**

> Lists some important auxiliary resources (e.g., the course website).

---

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