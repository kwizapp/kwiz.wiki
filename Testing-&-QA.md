### Code Quality
To ensure good code quality, we use the Sonarcloud platform to run static analysis on our code, and apply appropriate ESLint rules across our projects. Furthermore, all code is formatted using Prettier to ensure consistency. Github Actions run on each commit in a PR and ensure that both lint rules and formatting are adhered to.

## (DRAFT) Tooling

We use `eslint` and `prettier` to define consistent code formatting and code quality.

To ensure this consistency, we have a central [repository](https://github.com/kwizapp/kwiz-dotfiles) that contains the configuration for the whole organization.

See these [packages](https://github.com/kwizapp/kwiz-dotfiles/packages) for more information.