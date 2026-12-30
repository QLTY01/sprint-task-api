# Sprint Task API

A REST API for managing projects and their tasks. Users will be able to sign in,
create projects, and track the tasks inside them, seeing only the work they own
or belong to.

> **Status:** early development. The project foundation is in place; the
> features below are being added one pull request at a time.

## Planned features

- Projects and tasks stored in PostgreSQL
- Registration and login with rotating refresh tokens
- Role-based access and per-user ownership checks
- Pagination, filtering and sorting
- OpenAPI documentation

## Tech stack

NestJS 12, TypeScript (strict mode), Vitest, ESLint and Prettier.

## Getting started

Requires Node.js 22 or newer.

```bash
npm install
npm run start:dev
```

The API listens on <http://localhost:3000>. Set `PORT` to use another port.

## Scripts

| Command                | What it does                                |
| ---------------------- | ------------------------------------------- |
| `npm run start:dev`    | Run the API and restart on changes          |
| `npm run build`        | Compile to `dist/`                          |
| `npm run lint`         | Check the code with ESLint                  |
| `npm run lint:fix`     | Fix the lint problems that can be automated |
| `npm run format`       | Format every file with Prettier             |
| `npm run format:check` | Check formatting without changing files     |
| `npm test`             | Run unit tests                              |
| `npm run test:e2e`     | Run end-to-end tests                        |

## Contributing

`main` is protected. Create a branch, then open a pull request.
