**TOOD**
- [ ] what does this service do?
- [ ] how does it handle scaling etc?
- [ ] why this technology? why is it good for the use case?
- [ ] (in project README) add short desrciption of how to understand the code/repository structure -> (e.g., components/pages/services/util ....)

![Poster Service](architecture/Poster-Service.png)

> Micro — Asynchronous HTTP microservices

<https://github.com/zeit/micro>

This will act as a service that provides an access layer for the OMDB API. The service gets an IMDb-ID as a param and queries the OMDB API, after which it gets movie metadata and a high-fidelity poster path. We do not need any of the metadata besides the poster path.

Here we need to register for an API key [here](https://www.omdbapi.com/apikey.aspx).

### Why we discarded one dataset

Initially, the plan was to use the dataset **movielens-20m-posters-for-machine-learning**.

https://www.kaggle.com/ghrzarea/movielens-20m-posters-for-machine-learning

But after realizing that this dataset yields very low fidelity links to posters and does not provide a mapping of imdb-ids to poster, we decided to drop this dataset and opt for an API instead.