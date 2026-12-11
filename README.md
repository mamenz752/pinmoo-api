# Pinmoo API

## Local development

Requirements: JDK 25 and Docker Compose.

Start PostgreSQL and the API:

```sh
export POSTGRES_PASSWORD='choose-a-local-password'
docker compose -f db/docker-compose.yml up -d
SPRING_DATASOURCE_PASSWORD="$POSTGRES_PASSWORD" ./gradlew bootRun
```

The PostgreSQL data is stored in a named Docker volume and remains available
after stopping the container. Keep using the same `POSTGRES_PASSWORD` value
when restarting it; changing the environment variable does not change the
password of a database that has already been initialized. Stop PostgreSQL with:

```sh
docker compose -f db/docker-compose.yml down
```

The application listens on port 8080. There are no HTTP controller endpoints
yet, so requests to unmapped paths will return 404.

Run tests while PostgreSQL is running:

```sh
export POSTGRES_PASSWORD='the-same-password-used-to-start-PostgreSQL'
SPRING_DATASOURCE_PASSWORD="$POSTGRES_PASSWORD" ./gradlew test
```
