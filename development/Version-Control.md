> Also, we need to understand how you organized the versioning of your code. One suggestion is to extract the git branching graph and put some description on the model for branching you used, if any.

> Finally, report on the use of pull requests your were asked to use. We need to understand how you took advantage of them.

**TODO:** mention that we use tags to freeze the state of the app

**TODO:** add https://gitgraphjs.com/#0 figure for a general feature-branching -> add Example

**TODO:** mention git squashing

We use Git to collaboratively work on the same code base and manage different releases of our code. GitHub is, among other things, used as a remote repository and to create an organization and structure for the different repositories of our application.

## Simplified Git-Flow

To manage changes to the source code, we use a simplified [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) Workflow. The master branch serves as the release branch and is automatically deployed using CI. The dev branch contains the latest changes to the source code that have not been released yet. Feature branches are created for each new feature in development.

Merging changes from feature branches to the dev branch or from the dev branch to the master branch involves **making a pull request** and **going through a manual/automated review/approval cycle**. More specifically, the following restrictions apply for merges across all services:

**PR -> dev**

- PR must be approved by at least one reviewer
- status checks for formatting and linting (`check`) and building the docker container (`build_docker_hub`) must pass
- the PR must include the latest changes in `dev`

**dev -> master**

In addition to all of the above:

- PR must be approved by at least two reviewers
- code owners must approve any changes to files that they own (if defined)

## Repository Structure

We use separate repositories for the different microservices and combine them, alongside several auxiliary repositories, in an umbrella repository that is used for documentation, project planning, and files that need to be shared across all services (e.g., `docker-compose.yml`).

The structure of the umbrella repository can be broken down as follows:

- `ionic-app` contains the sources for the application frontend
- `kwiz-dotfiles` contains shared rulesets that make sure formatting and linting are consistent
- `kwiz-utils` contains library code that is used in more than one service (DRY)
- `kwizapp.github.io` contains the sources for <https://kwizapp.github.io>, our presentation deployment
- `metadata-service` contains the sources for the service managing movie metadata
- `nest-api` contains the sources for the GraphQL backend
- `poster-service` contains the sources for the service managing OMDB API requests
- `wiki` contains the documentation sources (the ones you are reading) in a `.md` format
