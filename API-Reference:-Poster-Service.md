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