# AEKKAPOB Properties BKK — Backend

AEKKAPOB Properties BKK is a Bangkok real estate marketplace built as a university team project. This Spring Boot API provides authentication, property browsing and submissions, and administrative functions for managing listings and promotions.

## Features

- Register and log in
- Browse and search houses
- Manage property submissions
- Support administrative listing and promotion workflows
- Provide API documentation through Swagger UI

## Tech Stack

- Java 21
- Spring Boot
- Spring Security and JWT
- PostgreSQL
- AWS S3 for property images
- Swagger / OpenAPI

## Run Locally with Docker Compose

Install and start Docker Desktop. Clone the repository and open a terminal at its root directory.

```bash
git clone https://github.com/KeamKRUB/p1-final-project-backend-aekkapob.git
cd p1-final-project-backend-aekkapob
```

### 1. Configure PostgreSQL

Create `Database/.env`. Use a local database name and password. Set `POSTGRES_USERNAME` to the same username configured for the PostgreSQL service in `Database/docker-compose.yml`. The `POSTGRES_USERNAME` value is used by the database health check.

```env
POSTGRES_DB=aekkapob
POSTGRES_PASSWORD=replace-with-a-local-password
POSTGRES_USERNAME=your-postgres-user

PGADMIN_DEFAULT_EMAIL=admin@example.com
PGADMIN_DEFAULT_PASSWORD=replace-with-a-local-password
```

Start PostgreSQL using the existing Compose file.

```bash
docker compose --env-file Database/.env -f Database/docker-compose.yml up -d --wait postgres
```

### 2. Configure the API

Create `project-SE/.env`. Set the database name, username, and password to match the PostgreSQL service. Set `JWT_SECRET_KEY` to a random secret of at least 32 bytes.

```env
SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/aekkapob
SPRING_DATASOURCE_USERNAME=your-postgres-user
SPRING_DATASOURCE_PASSWORD=replace-with-a-local-password
SPRING_DATASOURCE_DRIVER=org.postgresql.Driver
SPRING_JPA_HIBERNATE_DIALECT=org.hibernate.dialect.PostgreSQLDialect

JWT_SECRET_KEY=replace-with-a-random-secret-at-least-32-bytes

AWS_REGION=ap-southeast-1
AWS_BUCKET=your-s3-bucket-name
```

Image upload and retrieval require an S3 bucket and AWS credentials available to the API container. The frontend connects to the API through Docker Desktop's `host.docker.internal` hostname. [Docker Desktop networking documentation](https://docs.docker.com/desktop/features/networking/networking-how-tos/)

### 3. Build and start the API

```bash
docker compose -f project-SE/docker-compose.yml up -d --build
```

The API listens on port `8888`. Open [Swagger UI](http://localhost:8888/swagger-ui/index.html) to explore the endpoints. For example, [GET /houses](http://localhost:8888/houses) lists properties. A new database returns an empty list until properties are added.

### Stop the Services

Stop the API and PostgreSQL separately.

```bash
docker compose -f project-SE/docker-compose.yml down
docker compose --env-file Database/.env -f Database/docker-compose.yml down
```

To use the marketplace through the web app, see the [frontend setup guide](https://github.com/KeamKRUB/p1-final-project-aekkapob).
