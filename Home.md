![kwiz-logo](https://avatars2.githubusercontent.com/u/61687487?s=100&v=4)

### Table of Contents
* [Project](https://github.com/kwizapp/kwiz/wiki)
  * [Architecture](https://github.com/kwizapp/kwiz/wiki/Architecture)
  * [Datasets & APIs](https://github.com/kwizapp/kwiz/wiki/Datasets)
  * [Contribution Guide](https://github.com/kwizapp/kwiz/wiki/Contribution-Guide)
  * [CI / CD](https://github.com/kwizapp/kwiz/wiki/Continuous-Integration-&-Deployment)
  * [Testing & Code Quality](https://github.com/kwizapp/kwiz/wiki/Testing-&-QA)
* [Development Environment](https://github.com/kwizapp/kwiz/wiki/Development)
* [FAQ](https://github.com/kwizapp/kwiz/wiki/FAQ)
* [Links](https://github.com/kwizapp/kwiz/wiki/Links)

### Project
The premise of our game, which we call Kwiz, is to answer movie-related questions based on movie posters (we use movie as a general term, which also includes series). After starting the game, players are shown a blurred image of a movie poster that increasingly unblurs over the course of a short time period. As soon as players are ready to answer the question, they can tap the screen and are presented with a question related to the respective movie (e.g., “What is the name of the movie?”). The more seconds remain before tapping the screen, the more points users can collect with a correct answer. When guessing correctly, users can choose to double their points with a more challenging bonus question (e.g., “When was the movie released?”). Alternatively, users can collect their points and continue with the game until their lives have been depleted.

To incorporate exploration and learning, Kwiz presents users with a few key facts and trivia on a movie once the related questions have been completed. These facts include data from the main dataset (e.g., title and genre) as well as auxiliary data (e.g., movie posters).

Optionally, in the future, the previously described MVP of the game can be extended with additional question types by combining the existing dataset with external API resources. Such question types could include guessing...

* … the overall rating of a movie.
* … if a particular actor played in a movie
* … how much the production of a movie cost

Furthermore, the single-player MVP could also be extended with additional features like …

* … a “multiplayer mode” with online scoreboards and playing against friends
* … varying levels of difficulty, either by choice or automatic increase
* … a more gamified “Fruit Ninja” mode where wrong facts need to be slashed

![frontend mockups](https://user-images.githubusercontent.com/22471485/76832129-0bd9ea80-6829-11ea-8af1-ab222e4002aa.png)