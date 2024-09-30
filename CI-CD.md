# CI

For CI (Continuous Integration), we make heavy use of GitHub Actions

- [Build](https://github.com/Channel-Surfers/Channel-Surfers/tree/main/.github/workflows/build.yml)
- [Testing](https://github.com/Channel-Surfers/Channel-Surfers/tree/main/.github/workflows/build.yml)
- [Linting](https://github.com/Channel-Surfers/Channel-Surfers/tree/main/.github/workflows/lint.yml)

## Build

Build just checks that the app compiles and that documentation can be auto-generated using [TypeDoc](https://typedoc.org).

## Testing

Using [Vitest](https://vitest.dev), we have unit tests that test business logic of the application. Instead of mocking a database, we make use of [testcontainers](https://testcontainers.com).

# CD

For CD (Continuous Deployment), we make use of [Railway](https://railway.app)'s excellent simple setup features. Railway will automatically redeploy our application on a push to main.