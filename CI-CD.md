# CI (Continuous Integration)

For CI, we make heavy use of GitHub Actions

- [Build](https://github.com/Channel-Surfers/Channel-Surfers/tree/main/.github/workflows/build.yml)
- [Testing](https://github.com/Channel-Surfers/Channel-Surfers/tree/main/.github/workflows/build.yml)
- [Linting](https://github.com/Channel-Surfers/Channel-Surfers/tree/main/.github/workflows/lint.yml)

These three GitHub actions run every time a PR is made and if any of them fail, the PR will be blocked until it is updated to pass. 

## Build

Build just checks that the app compiles and that documentation can be auto-generated using [TypeDoc](https://typedoc.org).

## Testing

Using [Vitest](https://vitest.dev), we have unit tests that test business logic of the application. Instead of mocking a database, we make use of [testcontainers](https://testcontainers.com).

## Linting

We run [Prettier](https://prettier.io/) over any PRs to make sure that they use the same code style and [eslint](https://eslint.org/) to ensure that the code quality is good and they everything follows the expected guidelines.

# CD (Continuous Deployment)

## Production

For production deployment, we make use of [Railway](https://railway.app)'s excellent simple setup features. Railway is configured to automatically deploy to production when we merge a PR into main.

## Documentation

We also make use of [Typedoc](https://typedoc.org/) to generate documentation from our codebase.  This is automatically built and deployed to GitHub pages when a new PR is merged into main.