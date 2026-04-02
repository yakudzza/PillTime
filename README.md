# PillTime

PillTime is a client-server application for medication intake control.
At this step the repository contains only the infrastructure bootstrap for the backend: local PostgreSQL, environment variables, Docker assets and a minimal dev configuration.

## Branch Strategy

- `main` stores the stable public baseline.
- `develop` is the integration branch for backend work.
- Each backlog item should be implemented in a dedicated feature branch and merged into `develop`.

## Stack

- Java 17
- Spring Boot
- PostgreSQL
- Docker Compose

## Local Run

1. Copy environment template:

```bash
cp .env.example .env
```

2. Start PostgreSQL only:

```bash
docker compose up -d postgres
```

3. Run backend locally:

```bash
SPRING_PROFILES_ACTIVE=dev mvn spring-boot:run
```

4. Or start backend together with PostgreSQL:

```bash
docker compose up --build
```

Application endpoints:

- API base URL: `http://localhost:8080`
- Health-check: `GET /api/v1/system/health`

## Database Environment Variables

The backend uses the following variables:

- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `APP_PORT`
- `SPRING_PROFILES_ACTIVE`

## Scope Of Task 01

This iteration closes only the infrastructure block from the backlog:

- `docker-compose.yml` for PostgreSQL and backend startup;
- `.env.example` with database and application variables;
- `Dockerfile` for the future backend monolith image;
- basic `dev` application configuration;
- short instructions for local launch.

The included `pom.xml` and minimal Spring Boot application are only a technical stub to make backend container startup verifiable during the infrastructure task. Domain modules, OpenAPI and business logic remain outside the scope of task 01.
