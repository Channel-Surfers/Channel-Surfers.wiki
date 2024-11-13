Welcome to the Channel-Surfers wiki!

![image](https://github.com/user-attachments/assets/9f327b2a-5067-45d5-9013-173376756d00)

## Getting Started

### Requirements

1. Install [NodeJS](https://nodejs.org) (20+) and [npm](https://www.npmjs.com/)
2. Install [Docker](https://www.docker.com/)

### Database

Either have a postgres server running on your machine, or use

```sh
npm run db:start
```

to start one using our configuration.

### Environment Variables

Copy the `.env.example` file to `.env` and set the environment variables to their correct values.

Environment variables and their meaning:

| Variable                     | Type   | Description                                                                                    |
| ---------------------------- | ------ | ---------------------------------------------------------------------------------------------- |
| `PUBLIC_PREVIEW_HOST`        | string | Used to build the url for showing thumbnail/gif previews from Bunny                            |
| `PUBLIC_LIBRARY_ID`          | number | The id of the library to use with Bunny.  Used for building the URLs when interacting with it. |
| `POSTGRES_CONNECTION_STRING` | string | The connection string to connect the database                                                  |
| `DISCORD_CLIENT_ID`          | number | Id for the Discord OAuth2 app                                                                  |
| `DISCORD_CLIENT_SECRET`      | string | Secret for the Discord OAuth2 app                                                              |
| `GITHUB_CLIENT_ID`           | string | Id for the GitHub OAuth2 app                                                                   |
| `GITHUB_CLIENT_SECRET`       | string | Secret for the GitHub OAuth2 app                                                               |
| `BASE_URL`                   | string | Base url for redirects from OAuth. If not specified, defaults to `http://localhost:5173`       |

If you're using our command to start docker, your `POSTGRES_CONNECTION_STRING` will need to be `postgres://postgres:password@localhost/dev`.

### Building

```sh
npm install -D # Install dependencies
npm run dev    # Run server in development mode
```
