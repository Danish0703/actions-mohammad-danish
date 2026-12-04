# Todo app

React + TypeScript frontend, Spring Boot REST API, and PostgreSQL persistence. Create, edit, complete, search, filter, and delete tasks.

## Layout

```text
frontend/       React, TypeScript, Vite
backend/        Spring Boot, Maven wrapper, JPA, validation, Flyway
.env.example    Example database settings
```

## Requirements

- Node.js 22.12+ and npm.
- JDK 21+ on PATH.
- A running PostgreSQL server and an existing database/user.
- Maven is provided by the backend's Maven wrapper.

## Database

The backend defaults to `localhost:5433`, database `todo_app`, user `todo_app`. Set `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, and `DB_PASSWORD` to use another server. Flyway creates the tables automatically when the backend starts.

The existing project-local PostgreSQL runtime and saved tasks remain in the ignored `.local/` directory. To start that database manually, run from the repository root:

```powershell
& '.\.local\postgres\pgsql\bin\pg_ctl.exe' start -D '.\.local\postgres-data' -l '.\.local\postgres.log' -o '-h localhost -p 5433' -w
```

To stop it:

```powershell
& '.\.local\postgres\pgsql\bin\pg_ctl.exe' stop -D '.\.local\postgres-data' -m fast -w
```

Keep the existing `.env` and `.local/postgres-data` together. The password in `.env` belongs to that database; editing the file does not change the PostgreSQL role password.

## Run the backend

In one PowerShell terminal:

```powershell
cd 'C:\Users\muzam\Desktop\github\todo app\backend'
$env:DB_HOST = 'localhost'
$env:DB_PORT = '5433'
$env:DB_NAME = 'todo_app'
$env:DB_USERNAME = 'todo_app'
$env:DB_PASSWORD = (Get-Content -LiteralPath '..\.env' | Where-Object { $_ -match '^DB_PASSWORD=' }) -replace '^DB_PASSWORD=', ''
.\mvnw.cmd spring-boot:run
```

The password command reads the existing root `.env`; Spring Boot does not load that file automatically. If using your own PostgreSQL server, set `DB_PASSWORD` to that user's password instead and adjust the other connection settings.

The API listens on **http://localhost:8080**. Health: **http://localhost:8080/actuator/health**.

## Run the frontend

In another PowerShell terminal:

```powershell
cd 'C:\Users\muzam\Desktop\github\todo app\frontend'
npm.cmd ci
npm.cmd run dev
```

Open **http://localhost:5173**. In development, Vite proxies `/api` requests to `http://localhost:8080`; this avoids a browser cross-origin request. Use Ctrl+C in each terminal to stop the frontend and backend.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/todos` | List tasks, newest first |
| GET | `/api/todos/{id}` | Get one task |
| POST | `/api/todos` | Create a task |
| PUT | `/api/todos/{id}` | Update a task |
| PATCH | `/api/todos/{id}/completion` | Change completion |
| DELETE | `/api/todos/{id}` | Delete a task |

Create/update body:

```json
{"title":"Learn Spring Boot","description":"Build one small feature","completed":false}
```

Completion body: `{"completed":true}`. Titles are required and limited to 160 characters; notes are optional and limited to 1000. IDs are UUIDs.

## Verify

With PostgreSQL running and the connection environment variables set in your backend terminal:

```powershell
.\mvnw.cmd verify
```

Integration tests use a separate `todo_test` schema and roll back task changes.

From the frontend directory:

```powershell
npm.cmd run build
npm.cmd run lint
```

Credentials, local database files, dependencies, and build output are excluded by `.gitignore`.

## Docker Compose

Docker Compose runs the React app behind Nginx, the Spring Boot API, and PostgreSQL. Nginx proxies `/api` to the backend service, so the browser uses one local origin. The backend reaches PostgreSQL through Docker DNS at `db:5432`; `localhost` would incorrectly point back to the backend container.

1. Create a local environment file and set a non-placeholder password:

   ```powershell
   Copy-Item .env.example .env
   notepad .env
   ```

2. Build and start the full stack:

   ```powershell
   docker compose up --build
   ```

   Open **http://localhost:5173**. PostgreSQL is optionally reachable from the host at **localhost:5433**.

3. Stop containers while retaining saved tasks:

   ```powershell
   docker compose down
   ```

4. Stop containers and deliberately remove saved database data:

   ```powershell
   docker compose down --volumes
   ```

The named `todo_postgres_data` volume retains tasks across normal restarts. To run on different host ports, set `FRONTEND_PORT` and `POSTGRES_HOST_PORT` in `.env`.

## Deployment architecture

Two independent GitHub Actions workflows validate and deploy the applications:

| Workflow | Validates | Trigger paths | Production deployment |
| --- | --- | --- | --- |
| `.github/workflows/frontend-cicd.yaml` | npm install, available tests, lint, Vite build, Docker image | `frontend/**` | Push to `main` after validation |
| `.github/workflows/backend-cicd.yaml` | Maven dependencies, tests against PostgreSQL, JAR build, Docker image | `backend/**` | Push to `main` after validation |

Both workflows also run validation for pull requests targeting `main` and can be run with **workflow_dispatch**. Deployment jobs only run after their corresponding validation job succeeds. Each workflow uses dependency caching and a pinned Vercel CLI release.

Vercel's Git-based deployment is disabled in both project-level `vercel.json` files. Create two Vercel projects with root directories `frontend` and `backend`; the backend configuration selects Vercel's Container runtime and uses the backend `Dockerfile`.

### Required GitHub Actions secrets

| Secret | Purpose |
| --- | --- |
| `VERCEL_TOKEN` | Authenticates the Vercel CLI |
| `VERCEL_ORG_ID` | Vercel account or team identifier |
| `FRONTEND_VERCEL_PROJECT_ID` | Frontend Vercel project identifier |
| `BACKEND_VERCEL_PROJECT_ID` | Backend Vercel project identifier |

### Required runtime configuration

Configure these in the appropriate Vercel project rather than committing values to the repository:

| Project | Variable | Value |
| --- | --- | --- |
| Frontend | `VITE_API_BASE_URL` | Public backend origin, for example `https://your-backend.vercel.app` |
| Backend | `CORS_ALLOWED_ORIGINS` | Comma-separated frontend origins, for example `https://your-frontend.vercel.app` |

`VITE_API_BASE_URL` is compiled into the frontend build. The backend honors Vercel's `PORT` automatically, while Docker Compose sets `SERVER_PORT=8080`.

### Neon production database

Use Neon for the deployed backend and keep the Compose PostgreSQL volume local-only:

1. Add a Neon database to the backend Vercel project through the Vercel Marketplace or create it in Neon directly.
2. In Neon, select the pooled connection endpoint (the host normally contains `-pooler`) closest to the Vercel deployment region.
3. Set these **production** environment variables in the backend Vercel project from Neon connection details:

   | Variable | Value |
   | --- | --- |
   | `DB_HOST` | Neon pooled host |
   | `DB_PORT` | `5432` |
   | `DB_NAME` | Neon database name |
   | `DB_USERNAME` | Neon role |
   | `DB_PASSWORD` | Neon password |
   | `DB_SSL_MODE` | `require` |
   | `DB_MAX_POOL_SIZE` | `5` (adjust cautiously for the Neon connection limit) |

The application builds its JDBC URL with TLS from those variables. Alternatively, set `SPRING_DATASOURCE_URL` to a full JDBC URL such as `jdbc:postgresql://&lt;pooled-host&gt;/&lt;database&gt;?sslmode=require` and keep the username/password in `DB_USERNAME` and `DB_PASSWORD`. Never commit either form of the connection string.

## Deployed URLs

Add the real URLs after the two Vercel projects are created and their secrets/environment variables are configured:

- Frontend: `https://your-frontend.vercel.app`
- Backend: `https://your-backend.vercel.app`
