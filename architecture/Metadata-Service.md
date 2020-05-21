TODO: add basic repo structure overview in REPO

![Metadata Service](architecture/Metadata-Service.png)

The **Metadata Service** provides an API for movie metadata, such as the movie's title, revenue, release date etc.

It is built using [**micro**](https://github.com/zeit/micro), a library specific for asynchronous HTTP microservices. It is highly performant, simple to deploy and very lightweight.

> Micro — Asynchronous HTTP microservices

### Database

The **Metadata Service** is stateless, meaning that it does not store any particular state and can therefore be scaled easily should it be necessary. The data the API provides is stored in a a [Postgres](https://www.postgresql.org/) Database, which we are currently hosting on [Heroku](https://www.heroku.com/postgres).

### Data Hydration

To hydrate the database, we wrote a custom Python script that handles data cleaning, preprocessing and hydrating the database with movie data.
