To ensure our project dependencies stay up-to-date, we use <https://dependabot.com/> across all of our services.

`Dependabot` will perform a weekly check of all project dependencies and open a Pull Request for any dependencies that are outdated. As these pull requests include changelogs as well as links to all of the relevant resources, this procedure makes it very convenient to keep a project up-to-date.

While it would be possible to have `Dependabot` automatically merge dependencies based on CI status and predefined rules, we have decided to manually approve any changes to our application dependencies.

One example of such a `Dependabot PR` can be found here: <https://github.com/kwizapp/ionic-app/pull/141>