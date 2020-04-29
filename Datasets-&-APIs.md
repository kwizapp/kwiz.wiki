We will be mainly using two datasets. Additionally, we will be deloying one microservice per dataset, which allows for separation of concerns. The `metadata-service` will return metadata for a given movie whereas the `poster-service` will return a movie poster for a given IMDb.

### Movie Metadata
https://www.kaggle.com/rounakbanik/the-movies-dataset

### Movie Posters
https://www.omdbapi.com/

This will act as a service that provides an access layer for the OMDB API. The service gets an IMDb-ID as a param and queries the OMDB API, after which it gets movie metadata and a high-fidelity poster path. We do not need any of the metadata besides the poster path.

Here we need to register for an API key [here](https://www.omdbapi.com/apikey.aspx).

### Why we discarded one dataset
Initially, the plan was to use the dataset **movielens-20m-posters-for-machine-learning**.

https://www.kaggle.com/ghrzarea/movielens-20m-posters-for-machine-learning

But after realizing that this dataset yields very low fidelity links to posters and does not provide a mapping of imdb-ids to poster, we decided to drop this dataset and opt for an API instead.