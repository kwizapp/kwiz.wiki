# Version Control

We use Git to collaboratively work on the same code base and manage different versions of the code. GitHub is used as a remote repository and to create an organization and structure for the different repositories of our application.

## Simplified Git-Flow

To manage changes to the source code, we use a simplified Gitflow Workflow. The master branch serves as the release branch and is automatically deployed using CI. The dev branch contains the latest changes to the source code that have not been released yet. Feature branches are created for each new feature in development. Merging changes from feature branches to the dev branch or from the dev branch to the master branch involves **making a pull request** and **going through a review/approval cycle**.

## Repository Structure

We use separate repositories for the different microservices and combine them, alongside several auxiliary repositories, in an umbrella repository that is used for documentation/wiki, project planning, and global storage purposes (e.g., docker-compose.yml).

The structure of the umbrella repository can be broken down as follows:

- `ionic-app`
- `kwiz-dotfiles`
- `kwiz-utils`
- `kwizapp.github.io`
- `metadata-service`
- `nest-api`
- `poster-service`
- `wiki`
