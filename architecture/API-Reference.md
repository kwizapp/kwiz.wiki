## Nest API

...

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
