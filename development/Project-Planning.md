> We need to understand how you, as a group, scheduled the tasks for your project. Since you were asked to use an adapted Scrum methodology, we need to understand what you did exactly. You can attach screenshots of the Scrum/Kanban boards you used. It is important that you let us know the process you applied. Please, report a timeline that gives an overview of the development. You can use a Gantt chart, for instance.

**High Level**

- we use a [GitHub Kanban Board](https://github.com/orgs/kwizapp/projects/1) board to track stories/tasks/bugs as GitHub issues. Every implementation task and user story is formulated as a Github Issue that can be referred to from a PR when making changes anywhere in the code base.
- issues were worked on in a separate branches
- every merge needed a Pull Request and at least 1 review (2 from `master` into `dev`)

### Kanban Board

![Kanban Board](development/kanban-board.png)

## Development Workflow

Once the development started, the following methodology was applied:

![Workflow](development/workflow-sketch.png)

### Milestones

For this project we decided against using predifined sprints but to work in larger time spans - Milestones:

**MVP** - (until 03.04.2020) - minimum viable product

**v1.0.0** - (until 25.05.2020) - stable version with all planned features for version 1.0.0

**v2.0.0** - (no specified date) - additional features

### Project Planning

At the beginning of the project the following steps were taken to plan the work to be done:

- brainstorm ideas about possible features for the application
- create mockups screens in [Figma](https://www.figma.com/)
- decide which technologies we want to use

#### Coordination and Work Distribution

Work distributions was generllay considered: "first come first served" - meaning that whenever you did not have any issue assigned to yourself, you could pick one from the board. Also, we did not split up our team into backend/frontend responsibilities. This worked well for everyone, as we already knew each other before the course and we were sure that everyone would contribute their share to the project.

**Weekly Meetings:** We held online meetings in Microsoft Teams each week to decide on which features to implement next and to talk about the current progress, eventual problems and challenges. These meetings were very valuable, as it helped us stay on track for the goals that we set for ouselves (Milestones).

#### User Stories

In a next step, the GitHub Project was initialized with a Github Kanban Board. This step also involved having a meeting and writing User Stories, Issues and decide on the priority of each feature. In the end, we added the following user stories to the **User Stories** column.

- **Story: Metadata API** - provide movie metadata
- **Story: Poster API** - provide movie poster urls
- **Story: Landing Screen** - the home screen that players will see when they launch the application
- **Story: Blurred Poster Screen** - display a blurred movie poster which gets unblured over time
- **Story: Question Screen** - screen and mechanic for displaying possible answers to the user
- **Story: Success Screen** - screen and mechanic for when the player aswers a question correclty
- **Story: Failure Screen** - screen and mechanic for when the player aswers a question wrong
- **Story: Trivia Screen** - display interesting and related trivia to the currently asked for movie
- **Story: Game Over** - screen and mechanic for when the player looses
- **Story: Points Overlay** - components and mechanics to display and track the players points and lives
- **Story: Question Screen (Bonus)** - additional question type where the player can double the points
- **Story: Game Parameters** - allow for playing the game with different settings (e.g., difficulty)

Each user story has the same structure and includes multiple acceptance criteria. We enforced the structure by creating a [Github Issue Template](https://github.com/kwizapp/.github/blob/master/.github/ISSUE_TEMPLATE/user-story.md).

#### Issues and Tasks

Before implementing any feature, issues regarding the feature needed to be created. For this, the user stories were split up into more fine-grained tasks which we tracked as Issues on our board. The issues also followed a predefined structure as specified in our organization wide [Github Issue Template](https://github.com/kwizapp/.github/blob/master/.github/ISSUE_TEMPLATE/general.md). Whenever there was a story that belonged to the issue, we added a reference to the original story in the issue description.

![image](https://user-images.githubusercontent.com/22471485/82552765-05d2f380-9b63-11ea-99fc-e4d5a84a1f33.png)

In a final step, the issue was labeled and added to the project board. From there, any of the team members could assign the issue to himself and start working on it.

## Example Workflow

The following screenshots show an outtake of a feature implementation, namely **The Question Screen**, which shows 4 possible options that the user can choose from (select which movie was shown before).

**1. The issue is created and describes the criteria that need to be fulfilled**
![Issue](development/issue.png)

**2. After implementing the feature, the Pull Request is created**
![Issue](development/pull-request.png)

**3. Every merge into `dev` needs at least one approval. The PR is reviewed.**
![Issue](development/review.png)

**4. After making the requested changes, the PR can be merged. Multiple CI checks ensure good code quality.**
![Issue](development/merge.png)
