# Job Portal API

A production-style REST backend for a job portal, built with **Java 21 and Spring Boot 3**. Employers post jobs, candidates search and apply, and employers move applications through a hiring pipeline. Access is controlled with **JWT authentication and role-based authorization**.

> **Live demo:** _add your deployed URL here_ &nbsp;|&nbsp; **API docs:** `<your-url>/swagger-ui.html`

## Features

- **Authentication:** register / login, BCrypt-hashed passwords, stateless JWT (HS256), custom 401/403 JSON responses
- **Roles:** `CANDIDATE`, `EMPLOYER`, `ADMIN`, enforced with `@PreAuthorize` plus ownership checks in the service layer (an employer can only manage their own jobs)
- **Jobs:** create, update, soft-delete, public search with keyword / location / job type / minimum salary filters, sorting and pagination
- **Applications:** candidates apply once per job (enforced in code *and* by a database unique constraint), employers review applicants and set status `APPLIED -> SHORTLISTED -> REJECTED / HIRED`
- **Quality:** Bean Validation, global exception handler with one consistent error shape, DTOs (entities never leave the service layer), N+1 prevention with entity graphs, caching of hot reads, OpenAPI / Swagger UI, health endpoint
- **Delivery:** unit + integration tests, Dockerfile, docker-compose with PostgreSQL, GitHub Actions CI

## Tech stack

| Area | Choice |
|---|---|
| Language / framework | Java 21, Spring Boot 3.4 (Web, Data JPA, Security, Validation, Cache, Actuator) |
| Persistence | Hibernate / JPA, H2 (default, zero setup) or PostgreSQL |
| Security | Spring Security 6, JJWT 0.12 |
| Docs | springdoc-openapi (Swagger UI) |
| Testing | JUnit 5, Mockito, AssertJ, MockMvc, Spring Security Test |
| DevOps | Docker (multi-stage build), docker-compose, GitHub Actions |

## Architecture

```
            +-----------------------+
 HTTP  ---> |  JwtAuthFilter        |  validates Bearer token, sets SecurityContext
            +-----------+-----------+
                        v
            +-----------------------+
            |  Controllers          |  routing, @Valid, @PreAuthorize, DTO in/out
            +-----------+-----------+
                        v
            +-----------------------+
            |  Services             |  business rules, ownership checks, @Transactional, @Cacheable
            +-----------+-----------+
                        v
            +-----------------------+
            |  Repositories (JPA)   |  Spring Data, Specifications, entity graphs
            +-----------+-----------+
                        v
                 H2 / PostgreSQL

   GlobalExceptionHandler: every error -> { timestamp, status, error, message, path, fieldErrors }
```

**Data model:** `users` 1 --- * `jobs` (employer) and `users` 1 --- * `applications` * --- 1 `jobs` (candidate applies to job), with `UNIQUE(job_id, candidate_id)`.

## Run it

### Option 1: Maven (fastest)

Requires JDK 21 and Maven.

```bash
mvn spring-boot:run
```

The app starts on <http://localhost:8080> with an in-memory H2 database and demo data. Open <http://localhost:8080/swagger-ui.html>.

### Option 2: Docker Compose (app + PostgreSQL)

```bash
docker compose up --build
```

### Run the tests

```bash
mvn verify
```

## Demo accounts (seeded on first start)

| Role | Email | Password |
|---|---|---|
| Admin | `admin@jobportal.dev` | `Password@123` |
| Employer | `employer@jobportal.dev` | `Password@123` |
| Candidate | `candidate@jobportal.dev` | `Password@123` |

Set `SEED_ENABLED=false` for any real deployment (the demo password is public).

## API overview

| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | public | Create a `CANDIDATE` or `EMPLOYER` account, returns a JWT |
| POST | `/api/auth/login` | public | Log in, returns a JWT |
| GET | `/api/jobs` | public | Search: `keyword`, `location`, `jobType`, `minSalary`, `page`, `size`, `sortBy`, `direction` |
| GET | `/api/jobs/{id}` | public | Job details (cached) |
| POST | `/api/jobs` | EMPLOYER, ADMIN | Post a job |
| PUT | `/api/jobs/{id}` | owner / ADMIN | Update a job |
| DELETE | `/api/jobs/{id}` | owner / ADMIN | Close a job (soft delete) |
| GET | `/api/employer/jobs` | EMPLOYER, ADMIN | Jobs you posted |
| POST | `/api/jobs/{id}/apply` | CANDIDATE | Apply (once per job) |
| GET | `/api/applications/me` | CANDIDATE | My applications |
| GET | `/api/jobs/{id}/applications` | job owner / ADMIN | Applicants for a job |
| PATCH | `/api/applications/{id}/status` | job owner / ADMIN | Set status |

### Try it with curl

```bash
BASE=http://localhost:8080

# 1. Public search
curl "$BASE/api/jobs?keyword=java&location=Bengaluru&sortBy=createdAt&direction=desc"

# 2. Log in as the demo candidate and keep the token
TOKEN=$(curl -s -X POST $BASE/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"candidate@jobportal.dev","password":"Password@123"}' | sed -E 's/.*"token":"([^"]+)".*/\1/')

# 3. Apply to job 1
curl -X POST $BASE/api/jobs/1/apply -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"coverLetter":"I would love to join your team."}'

# 4. See my applications
curl $BASE/api/applications/me -H "Authorization: Bearer $TOKEN"
```

Error responses always look like this:

```json
{
  "timestamp": "2026-12-11T11:30:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/auth/register",
  "fieldErrors": { "email": "email must be a valid address" }
}
```

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `8080` | HTTP port (platforms like Render set this automatically) |
| `DB_URL` | in-memory H2 | e.g. `jdbc:postgresql://host:5432/jobportal` |
| `DB_USERNAME` / `DB_PASSWORD` | `sa` / empty | Database credentials |
| `JWT_SECRET` | dev value | **Must be overridden in production**, at least 32 characters |
| `JWT_EXPIRATION_MS` | `86400000` | Token lifetime (24 h) |
| `SEED_ENABLED` | `true` | Load demo users and jobs when the database is empty |
| `DDL_AUTO` | `update` | Hibernate schema mode (`validate` once you adopt migrations) |

## Deploy

1. Push this repository to GitHub.
2. On a host that runs Docker images from a Git repo (for example Render or Railway), create a **Web Service** from the repo and choose the **Docker** runtime. The `Dockerfile` is at the repo root.
3. Set `JWT_SECRET` to a long random value. With no database variables the app uses in-memory H2 (data resets on restart, fine for a demo). For persistent data, create a PostgreSQL database and set `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`.
4. Open `<your-url>/swagger-ui.html` and paste the live link at the top of this README.

## Design decisions

- **Stateless JWT** keeps the API horizontally scalable: no server-side session, any instance can validate a token.
- **DTO records** decouple the API contract from the database model and avoid lazy-loading and over-posting problems.
- **JPA Specifications** build the search query dynamically from optional filters, so there is one query path instead of many repository methods.
- **Soft delete** for jobs preserves application history and avoids orphaned records.
- **Defense in depth on duplicates:** a service-level check gives a friendly 409, and the database unique constraint (also mapped to 409) protects against race conditions.
- **Whitelisted sort fields and capped page size** stop clients from sorting on sensitive columns or requesting unbounded result sets.
- **Caching** uses Spring's cache abstraction with an in-memory store; switching to Redis is a dependency and configuration change, not a code change.

## Possible next steps

- Redis cache and rate limiting on auth endpoints
- Refresh tokens and logout / token revocation
- Flyway migrations instead of `ddl-auto=update`
- Resume upload (S3 / object storage) and email notifications on status changes
- Testcontainers-based integration tests against real PostgreSQL

See [`INTERVIEW_NOTES.md`](INTERVIEW_NOTES.md) for how to talk about this project in interviews.
