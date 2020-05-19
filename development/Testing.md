Our development process requires that only tested source code gets merged into the development branch (and later into the master branch). Thus, the [pull request template](https://github.com/kwizapp/.github/blob/master/.github/pull_request_template.md) on GitHub contains an item mentioning to write tests if necessary:

> Have you added tests where necessary? Do all the test pass?

To ensure that the implemented source code works as expected, we use both unit and end-to-end (e2e) tests. We run the tests locally, after each push to a pull request with GitHub Action and before building and deploying the docker images and the application.

We use the testing framework [Jest](https://jestjs.io/) for both unit and e2e tests and [supertest](https://www.npmjs.com/package/supertest) for the e2e tests to facilitate HTTP testing. To test the services of the `nest-api` we use Jest's mocking utilities.

Below are two examples of e2e tests testing the (i) REST API of the `metadata-service` and (ii) GraphQL API of the `nest-api`:

```js
it('fetches a list of random movies filtered to be different from a given movie',
    async () => {
  const response = await request(micro(server)).get('/?numMovies=3&
    differentFrom=tt0076759')
  expect(response.statusCode).toEqual(200)
  expect(response.body.length).toEqual(3)
  response.body.forEach((movie) =>
    expect(movie).toMatchObject({
      date_segment: expect.any(String),
      imdb_id: expect.any(String),
      title: expect.any(String),
    }),
  )
  expect(response.body.map((movie) => movie.imdb_id)).not.toContain('tt0076759')
})
```

```js
it('should return a specific movie with two random movies not released in the same
    year as the specified movie', () => {
  return request(app.getHttpServer())
    .post('/graphql')
    .send({
      query: `{
        movie(imdbId: "tt2395427") {
          imdbId title releaseYear posterPath
          randomMovies(num: 2, differentReleaseYear: true) {
            imdbId title releaseYear posterPath
          }
        }
      }`,
    })
    .expect(200)
    .then((response) => {
      const movie = response.body.data.movie
      expect(movie.imdbId).toBe(MOVIE.imdbId)
      expect(movie.title).toBe(MOVIE.title)
      expect(movie.releaseYear).toBe(MOVIE.releaseYear)
      expect(movie.posterPath).toBe(MOVIE.posterPath)

      expect(movie.randomMovies.length).toBe(2)

      let randomMovie = movie.randomMovies[0]
      expect(randomMovie.imdbId).not.toBe(MOVIE.imdbId)
      expect(randomMovie.title).not.toBe(MOVIE.title)
      expect(randomMovie.releaseYear).not.toBe(MOVIE.releaseYear)
      expect(randomMovie.posterPath).not.toBe(MOVIE.posterPath)

      randomMovie = movie.randomMovies[1]
      expect(randomMovie.imdbId).not.toBe(MOVIE.imdbId)
      expect(randomMovie.title).not.toBe(MOVIE.title)
      expect(randomMovie.releaseYear).not.toBe(MOVIE.releaseYear)
      expect(randomMovie.posterPath).not.toBe(MOVIE.posterPath)
    })
})
```

