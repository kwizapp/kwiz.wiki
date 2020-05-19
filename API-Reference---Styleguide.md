## Nest API

[Go to Repository](https://github.com/kwizapp/nest-api)



The `nest-api` provides the following requests to:

- Fetch metadata and the poster of a random movie
- Fetch metadata and the poster of a specific movie
- Optionally, get n random movies different from the random/specific movie
- Score a "poster guessing" question
- Score a "bonus" question

All requests should be made to the `/graphql` endpoint (e.g., `http://localhost:3000/graphql`).

### Fetching a specific or random movie

| Parameter              | Type      | Default | Description                                                                                                  |
| :--------------------- | :-------- | :------ | :----------------------------------------------------------------------------------------------------------- |
| `imdbId`               | `string`  | `-`     | Optional. IMDb ID, uniquely identifies a movie.                                                              |
| `randomMovies`         | `field`   | `-`     | Optional. Specifies that one or multiple additional random movie(s) should be returned.                      |
| `num`                  | `int`     | `1`     | Optional. Specifies how many additional random movies should be returned.                                    |
| `differentReleaseYear` | `boolean` | `false` | Optional. Specifies whether the random movie(s) should have a different release year than the specified one. |

_Note:_

- _If `imdbId` is used, a specific movie is returned. If the parameter is not added, a random movie is returned._
- _If `randomMovies` is added but no `num` is specified, one additional random movie is returned. `randomMovies` can completely be omitted, so that no additional random moves are returned._
- _If `differentReleaseYear` is added but no `imdbId` is specified, `differentReleaseYear` will not be considered._

**Example**

Request:

```
query {
  movie(imdbId: "tt1431045") {
    imdbId title releaseYear posterPath
    randomMovies(num: 3, differentReleaseYear: true) { imdbId title releaseYear posterPath }
  }
}
```

Response:

```json
{
  "data": {
    "movie": {
      "imdbId": "tt1431045",
      "title": "Deadpool",
      "releaseYear": 2016,
      "posterPath": "https://m.media-amazon.com/images/M/MV5BYzE5MjY1ZDgtMTkyNC00MTMyLThhMjAtZGI5OTE1NzFlZGJjXkEyXkFqcGdeQXVyNjU0OTQ0OTY@._V1_SX300.jpg",
      "randomMovies": [
        {
          "imdbId": "tt1318514",
          "title": "Rise of the Planet of the Apes",
          "releaseYear": 2011,
          "posterPath": "https://m.media-amazon.com/images/M/MV5BYzE3ZmNlZTctMDdmNy00MjMzLWFmZmYtN2M5N2YyYTQ1ZDJjXkEyXkFqcGdeQXVyNTAyODkwOQ@@._V1_SX300.jpg"
        },
        {
          "imdbId": "tt0076759",
          "title": "Star Wars",
          "releaseYear": 1977,
          "posterPath": "https://m.media-amazon.com/images/M/MV5BNzVlY2MwMjktM2E4OS00Y2Y3LWE3ZjctYzhkZGM3YzA1ZWM2XkEyXkFqcGdeQXVyNzkwMjQ5NzM@._V1_SX300.jpg"
        },
        {
          "imdbId": "tt3896198",
          "title": "Guardians of the Galaxy Vol. 2",
          "releaseYear": 2017,
          "posterPath": "https://m.media-amazon.com/images/M/MV5BNjM0NTc0NzItM2FlYS00YzEwLWE0YmUtNTA2ZWIzODc2OTgxXkEyXkFqcGdeQXVyNTgwNzIyNzg@._V1_SX300.jpg"
        }
      ]
    }
  }
}
```

### Get scores for a "poster guessing" question

| Parameter          | Type     | Description                                                                                 |
| :----------------- | :------- | :------------------------------------------------------------------------------------------ |
| `imdbId`           | `string` | IMDb ID, uniquely identifies a movie. This is the id of the blurred poster that was shown.  |
| `selectedTitle`    | `string` | The title that was selected as the answer.                                                  |
| `remainingSeconds` | `int`    | The number of remaining seconds when the player tapped the screen to guess the movie title. |

**Example**

Request:

```
query {
  scoreTitleResponse(
    imdbId: "tt1431045",
    selectedTitle: "Deadpool",
    remainingSeconds: 5
  )
}
```

Response:

If the player scores zero points, the answer is incorrect and therefore one life is deducted.

```json
{
  "data": {
    "scoreTitleResponse": 500
  }
}
```

### Get scores for a "bonus" question

| Parameter             | Type       | Description                                                                           |
| :-------------------- | :--------- | :------------------------------------------------------------------------------------ |
| `imdbIds`             | `[string]` | IMDb IDs, uniquely identifying movies. Ordered by release year in increasing order.\* |
| `titleQuestionScores` | `int`      | The points scored in the "poster guessing" question.                                   |

\* This means that the player choses the order of the movie releases. The `imdbId`s are then sent to the API in this order. The API then checks whether they are sorted by their release years in increasing order.

**Example**

Request:

```
query {
  scoreBonusResponse(
    imdbIds: ["tt0145487", "tt0468569", "tt1431045"],
    titleQuestionScores: 350
  )
}
```

Response:

If the answer is correct, the points are doubled. If the answer is incorrect, no points are awarded.

```json
{
  "data": {
    "scoreBonusResponse": 700
  }
}
```

## Poster Service

[Go to Repository](https://github.com/kwizapp/poster-service)

This service is responsible for returning urls of movie poster images for a specific `IMDb id`. It acts as a middleware and talks directly to https://www.omdbapi.com/. From there it fetches the poster-url and returns it.

**query**

`/?id=<id>&size=<size>`

| Parameter | Type     | Description                                                       |
| :-------- | :------- | :---------------------------------------------------------------- |
| `id`      | `string` | **Required**. IMDb ID, unique to a film                           |
| `size`    | `number` | _Optional_. Size of the movie poster. Integer between [300, 1000] |

#### Examples

**Fetching a Poster by ID**

```bash
http://localhost:3002/?id=tt1477834
```

```json
{
  "poster": "https://m.media-amazon.com/images/M/MV5BOTk5ODg0OTU5M15BMl5BanBnXkFtZTgwMDQ3MDY3NjM@._V1_SX300.jpg"
}
```

**Fetching a Poster by ID with Size**

```bash
http://localhost:3002/?id=tt3896198&size=450
```

```json
{
  "poster": "https://m.media-amazon.com/images/M/MV5BNjM0NTc0NzItM2FlYS00YzEwLWE0YmUtNTA2ZWIzODc2OTgxXkEyXkFqcGdeQXVyNTgwNzIyNzg@._V1_SX450.jpg"
}
```

## Metadata Service

[Go to Repository](https://github.com/kwizapp/metadata-service)

This service provides metadata for movies. The `metadata-service` API is simple and provides two main modes of operation:

1. Fetching a single, specific movie given its `ImdbID`
2. Fetching a list of random movies (1-n items) with optional filtering applied

### Fetching a specific movie

`/?imdbId=<id>`

| Parameter | Type     |  Default  | Description                                                                                                            |
| :-------- | :------- | :-------: | :--------------------------------------------------------------------------------------------------------------------- |
| `imdbId`  | `ImdbID` | undefined | Optional. IMDb ID, uniquely identifies a movie. The service will return random movie(s) if the parameter is not given. |

**Example:**

`http://localhost:3003/?imdbId=tt3450958`

**Returns:**

```json
[
  {
    "imdb_id": "tt3450958",
    "budget": "152000000",
    "homepage": "http://www.foxmovies.com/movies/war-for-the-planet-of-the-apes",
    "original_language": "en",
    "original_title": "War for the Planet of the Apes",
    "overview": "Caesar and his apes are forced into a deadly conflict with an army of humans led by a ruthless Colonel. After the apes suffer unimaginable losses, Caesar wrestles with his darker instincts and begins his own mythic quest to avenge his kind. As the journey finally brings them face to face, Caesar and the Colonel are pitted against each other in an epic battle that will determine the fate of both their species and the future of the planet.",
    "popularity": 146.161786,
    "poster_path": "/3vYhLLxrTtZLysXtIWktmd57Snv.jpg",
    "release_date": "2017-07-11",
    "revenue": 369907963,
    "runtime": 140,
    "status": "Released",
    "tagline": "For freedom. For family. For the planet.",
    "title": "War for the Planet of the Apes",
    "video": false,
    "vote_average": 6.7,
    "vote_count": 1675,
    "release_year": 2017,
    "date_segment": "2"
  }
]
```

### Fetching a list of random movies

`/?numMovies=<MovieCount>&differentFrom=<OtherImdbID>&notReleasedIn=<ReleaseYear>`

| Parameter       | Type      |  Default  | Description                                                                               |
| :-------------- | :-------- | :-------: | :---------------------------------------------------------------------------------------- |
| `numMovies`     | `Integer` |     1     | Optional. Defines how many results should be fetched when fetching random movies.         |
| `differentFrom` | `ImdbID`  | undefined | Optional. Defines a base `ImdbID` that will not be included in any random results.        |
| `notReleasedIn` | `Integer` | undefined | Optional. Defines a release year that movies in the random results should not be from. \* |

_\* If `notReleasedIn` is specified, the random results will have distinct release years (i.e., the release year will be different from the specified release year and there will not be two random results having the same release year.)._
