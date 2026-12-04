# Noxorbit

**An intelligent collaborative workspace — built to bring people, projects and progress together.**

Noxorbit is a full-stack web application in active development. Its current focus is a reliable workspace for organising team projects, tasks and personal goals. Intelligent workspace features are part of the longer-term product vision, not a claim of shipped AI functionality.

## Development approach and my contribution

Noxorbit is a personal learning and product-development project. I implemented registration and login with technical guidance and created the initial users, OTP and session tables. I used AI-assisted development to extend the workspace, project, task and other application features, and relied on guidance for the additional database migrations.

I also direct the product design, review application workflows and test changes. My understanding of frontend development, database design and the wider implementation is still developing. The full feature list below describes the application, not a claim that I independently wrote every component.

## Current functionality

| Area | Capabilities |
| --- | --- |
| Authentication | Registration, email OTP verification, login, logout and password recovery |
| Workspaces | Workspace creation, editing, membership and invitations |
| Projects | Workspace-scoped projects, project status and participant management |
| Tasks | Task creation, assignment, status updates, personal task view and recycle bin |
| Collaboration | Workspace activity history and in-app notifications |
| Personal workspace | Goals, milestones and goal activity |
| Account settings | Profile, password, email change, sessions and preferences |

## Technology stack

| Layer | Tools |
| --- | --- |
| Frontend | React, JavaScript, CSS, Vite, Lucide |
| Backend | Go 1.25, standard-library HTTP server and routing |
| Database | PostgreSQL (Supabase), pgx |
| Authentication | Cookie-based sessions, OTP email verification |
| Email | Gmail SMTP |
| Quality checks | Go tests, Go vet, ESLint, Vite build, GitHub Actions |

## Architecture

```mermaid
flowchart LR
    UI[React frontend] -->|HTTP JSON and session cookie| API[Go HTTP API]
    API --> H[Handlers and authorization]
    H --> R[Repositories]
    R --> DB[(PostgreSQL)]
    H --> E[Email service]
    E --> SMTP[Gmail SMTP]
```

The browser communicates with the Go API rather than directly with the database. Backend handlers validate requests and authenticated sessions; repositories handle persistence and enforce data-access rules. The workspace and project scopes are checked server-side.

## Local development

**Prerequisites:** Go 1.25+, Node.js 24 (matching CI), npm, an appropriately provisioned PostgreSQL database and SMTP credentials for email-dependent flows.

Clone the repository:

```sh
git clone https://github.com/MaryJane-09/noxorbit.git
cd noxorbit
go mod download
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp` if needed.

Configure the local `.env` using the example file:

- `DATABASE_URL`: PostgreSQL connection string.
- `GMAIL_ADDRESS` and `GMAIL_APP_PASSWORD`: email sender credentials for verification and invitation workflows.
- `FRONTEND_URL`: frontend address for links where required.

Keep credentials private. Never commit `.env`.

**Database setup:** review the [migration instructions](backend/migrations/README.md) and [SQL migration files](backend/migrations). The migrations build on existing authentication tables and are not a complete fresh-database bootstrap. Use a development database with the required base schema, review dependencies, and apply pending migrations in order; do not rerun already-applied migrations blindly.

Start the backend from the repository root:

```sh
go run ./backend/cmd/server
```

In a second terminal:

```sh
cd frontend
npm ci
npm run dev
```

Open the Vite development URL (normally `http://localhost:5173`). The local API listens on `http://localhost:8080`; its health endpoint is `/health`.

## Quality checks

From the repository root:

```sh
go test ./backend/...
go vet ./backend/...
npm ci --prefix frontend
npm run lint --prefix frontend
npm run build --prefix frontend
npm run test:deadlines --prefix frontend
```

[GitHub Actions](https://github.com/MaryJane-09/noxorbit/actions) runs backend tests and vet, frontend lint and build on pushes to main and pull requests. The deadline test command is available separately.

## Repository structure

```text
noxorbit/
  backend/
    cmd/server/     # HTTP server entry point
    config/         # Environment configuration
    internal/       # Domain handlers, repositories, auth and services
    migrations/     # Incremental PostgreSQL schema changes
  frontend/
    src/            # React UI, components and API client
    public/         # Public frontend assets
  docs/             # Product and engineering notes
  .github/workflows/
```

## Documentation

- [Product requirements](docs/prd.md)
- [Product vision](docs/vision.md)
- [Architecture ideas](docs/architecture.md)
- [Database notes](docs/database.md)
- [API notes](docs/api.md)
- [Roadmap](docs/roadmap.md)

Some detailed design notes reflect earlier milestones and planned features; the source code is the current implementation reference.

## Project status

Active development. Local-first setup is currently documented; the frontend API URL and backend CORS allowlist are development-oriented. A reproducible fresh-database setup, production configuration, deployment and further end-to-end validation remain improvement areas. No public hosted demo or independently measured performance metrics are claimed here.
