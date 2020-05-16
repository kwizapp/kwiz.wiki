# Datasets

Datasets and APIs provide the backbone for the functionality of our application. Kwiz depends on two main sources of information:

- `The Movies Dataset` as published on [Kaggle](https://www.kaggle.com/rounakbanik/the-movies-dataset)
- `The Open Movie Database` as exposed through an [API](https://omdbapi.com/)

Each of the data sources used in `Kwiz` is managed by a separate microservice. More specifically, the `metadata-service` returns metadata for a given movie whereas the `poster-service` returns a movie poster for a given IMDb.

More information on the structure of our microservices can be found in the [Architecture](https://github.com/kwizapp/kwiz/wiki/Architecture) section of the wiki.
