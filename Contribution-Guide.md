### Version Control
We use Git to collaboratively work on the same code base and manage different versions of the code. GitHub is used as a remote repository and to create an organization and structure for the different repositories of our application. We use four separate repositories for the different microservices and combine them in a fifth umbrella repository that is used for documentation/wiki, project planning, and global storage purposes (e.g., docker-compose.yml).

### Project Planning
We use GitHub Kanban Boards to plan the implementation of the application and to monitor the progress of the implementation Issues and Pull Requests (PR). Every implementation task is formulated as an issue that can be referred to from a PR when making changes to the code base.

![kwiz-kanban-board](https://user-images.githubusercontent.com/22471485/76835353-33cc4c80-682f-11ea-823e-52d65b53799b.png)

The main Kanban Board can be found [here](https://github.com/orgs/kwizapp/projects)

### Workflow
To manage changes to the source code, we use a simplified Gitflow Workflow. The master branch serves as the release branch and is automatically deployed using CI. The dev branch contains the latest changes to the source code that have not been released yet. Feature branches are created for each new feature in development. Merging changes from feature branches to the dev branch or from the dev branch to the master branch involves **making a pull request** and **going through a review/approval cycle**.

### Code Quality
To ensure good code quality, we use the Sonarcloud platform to run static analysis on our code, and apply appropriate ESLint rules across our projects. Furthermore, all code is formatted using Prettier to ensure consistency. Github Actions run on each commit in a PR and ensure that both lint rules and formatting are adhered to.