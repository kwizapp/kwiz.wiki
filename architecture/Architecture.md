![Kwiz Architecture](architecture/Architecture.png)

`Kwiz` is a cross-platform application built using the [Ionic](https://ionicframework.com/) framework and [React](https://reactjs.org/). This allows for easy deployment to both web and mobile platforms without having to specifically optimize code for each deployment.

The backend of the application is based on [Nest.js](https://nestjs.com/) and communicates with the frontend using [GraphQL](https://graphql.org/). Both Ionic and Nest.js are based on [Node.js](https://nodejs.org/en/) and [TypeScript](https://www.typescriptlang.org/), which enables a seamless switch between projects while sharing much of the auxiliary code for development and deployment.

The data backing the application will be provided by two microservices based on the minimal [micro](https://github.com/zeit/micro) framework for Node.js. Each of these microservices provides different data related to movies. The `metadata-service` provides key information about movies and is connected to a postgres database. The `poster-service` on the other hand provides movie posters for specific IMDb IDs. This service has no database, but talks directly to another API (OMDB API). Both services expose a REST-API for data fetching. The backend will fetch data from these microservices independently and provide the game with all data through the unified GraphQL endpoint.

### Microservice Architecture

We employ a microservice architecture as it comes with a lot of benefits including:
* **Modularity:** each module has one job and is isolated from the others, making development and testing easier
* **Scalablity:** each service runs independently and can therefore be scaled if necessary
* **Development:** as the services are independent of each other, it allows for teams to work in parallel 
