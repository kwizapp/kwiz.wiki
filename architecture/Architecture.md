**TODO:** add paragraph about micro service architecture and benefits etc.

![Kwiz Architecture](architecture/Architecture.png)

`Kwiz` is a cross-platform application built using the [Ionic](https://ionicframework.com/) framework and [React](https://reactjs.org/). This allows for easy deployment to both web and mobile platforms without having to specifically optimize code for each deployment.

The backend of the application is based on [Nest.js](https://nestjs.com/) and communicates with the frontend using [GraphQL](https://graphql.org/). Both Ionic and Nest.js are based on [Node.js](https://nodejs.org/en/) and [TypeScript](https://www.typescriptlang.org/), which enables a seamless switch between projects while sharing much of the auxiliary code for development and deployment.

The data backing the application will be provided by two microservices based on the minimal [micro](https://github.com/zeit/micro) framework for Node.js. Each of these microservices is associated with a separate data source and exposes a REST-API for data fetching. The backend will fetch data from these microservices independently and provide the game with all data through the unified GraphQL endpoint.
