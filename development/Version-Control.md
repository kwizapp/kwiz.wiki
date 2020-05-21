**TODO:** add https://gitgraphjs.com/#0 figure for a general feature-branching -> add Example

We use Git to collaboratively work on the same code base and manage different releases of our code. GitHub is, among other things, used as a remote repository and to create an organization and structure for the different repositories of our application.

## Simplified Git-Flow

To manage changes to our source code, we use a simplified [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) Workflow.

![Branching Strategy](development/branching.png)

More specifically, we apply the following procedures:

- The `master` branch serves as the release branch and is automatically deployed to production using Github Actions. Releases are tagged on the `master` branch to provide easy access to release snapshots.
- The `dev` branch contains the latest changes to the source code that have been merged but not yet released. The `dev` branch is automatically deployed to a separate staging environment.
- Separate feature branches are created for each code change.
- Direct (force) pushes to the `dev` or `master` branch have been disabled.

## Pull Requests and Code Review

Merging changes from feature branches to the dev branch or from the dev branch to the master branch involves **making a pull request** and **going through a manual/automated review/approval cycle**. Whenever possible, restrictions are enforced using settings in the Github interface.

### Merging Feature Branches (`feature` -> `dev`)

![Feature to Dev](development/merge-dev.png)

To merge a code change into the `dev` branch, the following restrictions apply for merges across the services:

- PRs must be approved by at least one reviewer (other than the author)
- The following automated status checks must pass:
  - Formatting and linting (`check`) are coherent with our guidelines
  - Building the docker container (`build_docker_hub`) yields a valid image

When a feature branch is merged into the `dev` branch, it must be **squashed** to ensure a clean history on the `dev` and `master` branches.

### Cutting a New Release (`dev` -> `master`)

![Dev to Master](development/merge-master.png)

In addition to all of the restrictions that apply for feature branches, the following additions apply:

- PRs must be approved by at least two reviewers (other than the author)
- Code owners, if defined, must approve any changes to files that they own

Once a release has been **merged** into the `master` branch by means of a release PR (e.g., `Release v1.0.1`), a corresponding tag is created to make snapshots easily accessible.

### Auxiliary Repositories

While the crucial auxiliary repositories (`kwiz-utils` and `kwiz-dotfiles`) are subject to the same restrictions as listed above, less crucial ones apply relaxed procedures where PRs can be made directly against the master branch, and direct pushes can be permitted.
