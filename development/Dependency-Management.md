<img src="https://user-images.githubusercontent.com/22471485/82564409-0080a380-9b79-11ea-9c11-5a7286fd6738.png" width="150" height="150" />

To ensure our project dependencies stay up-to-date, we use <https://dependabot.com/> across all of our services. With this setup, it should, in principle, not be necessary to update dependencies manually (even though that might sometimes be more efficient).

`Dependabot` will perform a weekly check of all project dependencies and open a Pull Request for any dependencies that are outdated. As these pull requests include changelogs as well as links to all of the relevant resources, this procedure makes it very convenient to keep a project up-to-date.

While it would also be possible to have `Dependabot` automatically merge dependencies based on CI status and predefined rules, we have decided to manually approve any changes to our application dependencies.

One example of a `Dependabot PR` can be found here: <https://github.com/kwizapp/ionic-app/pull/141>