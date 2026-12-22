# Course management platform

A full-stack JavaScript application built for the Verzel technical challenge. Visitors can browse the public homepage and register. Signed-in users can manage course modules and lessons in an administrative dashboard.

**React · Node.js · Sequelize · PostgreSQL · JWT · Docker Compose**

## Explore the application

- [Frontend pages](frontend/src/pages) include login, registration, the dashboard and module management.
- [Backend routes](backend/src/routes.js) connect HTTP endpoints to [controllers](backend/src/controllers) for authentication, users, modules and classes.
- [Backend documentation](backend) describes the API. The [database layer](backend/src/database) contains the database setup.

## Run with Docker Compose

Install Docker with the Compose plugin. From the repository root, run

```sh
docker compose up -d
docker compose ps
```

The [Compose file](docker-compose.yml) exposes the frontend on port 8000, the API on port 3000 and PostgreSQL on host port 5433. Open [the local frontend](http://localhost:8000) after the services start. If a service exits, inspect its logs with `docker compose logs backend` or `docker compose logs frontend`.

## Run the JavaScript services separately

With PostgreSQL configured for the backend, run `yarn install --frozen-lockfile` and `yarn start` in each of the [backend](backend) and [frontend](frontend) directories, using separate terminals.

## Walkthrough

Register a local test user, sign in and check the dashboard totals. Create a module, add a lesson, edit its title and confirm the change in the list. Remove only the sample records you created. Use `docker compose down` to stop the local stack.
