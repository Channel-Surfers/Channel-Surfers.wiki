To ensure the testability of business logic, we have small pieces of business logic separated into functions that can be tested
individually. Most of these service functions act as simple wrappers around SQL queries. Others will have more complexity.

Existing services:
- Channel Service `src/lib/server/services/channel.ts`

These channels are tested using their corresponding `.spec.ts` files.

These are made using the following:
- [PostgreSQL](https://www.postgresql.org/)
- [Drizzle](https://orm.drizzle.team/)
- [Effect.ts](https://effect.website/)

We use *Effect* to more safely consume our service functions. Instead of worrying about handling errors with try catches,
you have all sorts of helper methods and types instead. Effect enables us to use errors as values more similar to Rust, Go, or
any half decent functional programming language. These service methods will more often use effect [generators](https://effect.website/docs/guides/essentials/using-generators). The documentation is a decent resource for getting acclimated to these types and methods.