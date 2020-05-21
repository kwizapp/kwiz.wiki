![Poster Service](architecture/Poster-Service.png)

The **Poster Service** provides an API for movie poster urls by querying the [OMDB API](http://www.omdbapi.com/).

It is built using [**micro**](https://github.com/zeit/micro), a library specific for asynchronous HTTP microservices. It is highly performant, simple to deploy and very lightweight.

> Micro — Asynchronous HTTP microservices

The **Poster Service** is stateless, meaning that it does not store any particular state and can therefore be scaled easily should it be necessary.

This will act as a service that provides an access layer for the OMDB API. The service gets an IMDb-ID as a param and queries the OMDB API, after which it gets movie metadata and a high-fidelity poster path. We do not need any of the metadata besides the poster path.

Here we need to register for an API key [here](https://www.omdbapi.com/apikey.aspx).
