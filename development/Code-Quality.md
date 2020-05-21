To ensure a high level of source code quality, we use a bunch of different tools and techniques which are described below. As the source code of all repositories is written with TypeScript and JavaScript, most of the tools and techniques can be applied in all repositories.

## Source Code Documentation

We use different types of documentation for `kwiz` which are listed below. This ensures that people new to this repository can understand (i) what this application is about, (ii) how it was implemented, (iii) how it can be extended, and (iii) how it can be built and deployed.

- **README**s (e.g., [metadata-service](https://github.com/kwizapp/metadata-service)) that describe the purpose and structure of the repository, how it can be installed, started, and tested.
- **API Documentation**s (e.g., [nest-api](https://github.com/kwizapp/kwiz/wiki/API-Reference:-Nest-API)) describe in detail which requests can be made to the REST and GraphQL endpoints and what the parameters and their default values are as well as examples of requests and their responses.
- The **Component Dcoumentation** ([ionic-app](https://kwizapp.github.io/ionic-app/) only) describes the React pages and UI components of the Ionic application and which parameters they have.
- This **Wiki** that explains the idea of the `kwiz` application and provides all related documentation.
- **Source Code Comments** using [JSDoc](https://jsdoc.app/about-getting-started.html) to explain what the purpose of a class or module is and how a single method or line of code works. An example is provided below:

```js

/**
 * Build the URL to get information about a specific or one/multiple random
 * movie(s) from the `MetadataService`.
 *
 * @param imdbId - The IMDb ID of the movie to fetch some metadata for.
 *                 This parameter is optional. If it is not supplied, one or
 *                 more random movies are returned.
 * @param numMovies - The number of random movies to return.
 *                    This parameter is optional and only considered if there
 *                    is no IMDb ID given. If this parameter is not supplied,
 *                    exactly one movie will be returned.
 * @param differentFrom - An optional IMDb ID specifying a movie that should not be
 *                        included in the returned movies. If it is not supplied,
 *                        any movies can be returned.
 * @param differentReleaseYear - An optional parameter specifying a year, in which
 *                               non of the returned movies should be released in.
 */
export const buildMetadataServiceURL = (
  imdbId: string = null,
  numMovies: number = 1,
  differentFrom: string = null,
  differentReleaseYear: number = 0,
): string => {
  ...
};
```

## Linting and Formatting

We apply appropriate [ESLint](https://eslint.org/) rules across our projects to statically analyze the source code to find and fix problems. Moreover, we use [Prettier](https://prettier.io/) to format the source code to ensure consistency across commits of different developers.

Both checks are automatically performed before every commit (locally) and also integrated in the CI pipeline.

To ensure consistency of linting and formatting rules across repositories, we have created an auxiliary [repository](https://github.com/kwizapp/kwiz-dotfiles) with packages that contain configurations that we can reuse across the entire organization. See the [packages](https://github.com/kwizapp/kwiz-dotfiles/packages) for more information.

## Static Analysis

To ensure good code quality, we use the Sonarcloud platform to run static analysis on our code.

| Service | Maintainability |
| ------- | --------------- |
| ionic-app | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_ionic-app&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_ionic-app) |
| nest-api | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_nest-api&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_nest-api) |
| metadata-service | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_metadata-service&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_metadata-service) |
| poster-service | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=kwizapp_poster-service&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=kwizapp_poster-service) |

## Issue and Pull Request Templates

To work with uniform issue and pull request descriptions and to guarantee that every step of our workflow has been followed before new changes are introduced into the code base, we use custom [Templates](https://github.com/kwizapp/.github) providing the structure and check lists for issues and pull requests. Amongst others, they require that tests haven been written/adjusted and that the documentation has been extended. Read more about testing [here](https://github.com/kwizapp/kwiz/wiki/Testing).

