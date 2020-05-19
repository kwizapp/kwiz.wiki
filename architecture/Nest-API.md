![Nest API](architecture/Nest-API.png)

The **Nest API** is responsible for fetching data from the _Metadata Service_ and the _Poster Service_ and is used by the _Ionic App_ as the single source of data through the exposed GraphQL API.
As the name suggests, the API uses [Nest.js](https://nestjs.com/), which is
> a progressive Node.js framework for building efficient, reliable and scalable server-side applications.

Under the hood, [Express](https://expressjs.com/) is used to build the HTTP Server.

The Nest application itself is stateless, meaning that incoming requests are answered by querying the two services for metadata and posters, structuring the data, and returning it whereby no information is stored persistently. Based on that and with the use of Docker, it is easy to scale the application.

While there are two REST services providing all the required data used for the kwiz application, introducing this GraphQL API is advantageous beacuse of the following reasons:

- There is only one endpoint the frontend (Ionic App) needs to query to get the relevant data.
- The whole application logic is separated from both the user interface and data sources.
- The interface and resolvers of GraphQL provide a convenient way of querying the data and selecting different fields from objects from different pages.
- Substituting or extending the data sources is easy due to the modularized style of the architecture.
