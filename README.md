# LocalMindAPI V2

**Community question-and-answer platform · High-performance Laravel deployment**

LocalMindAPI is a forum-style web application where users can publish questions, reply to discussions and bookmark questions. It combines a Laravel REST API with a Nuxt frontend, a legacy Blade web interface, relational data modeling and role-based administration. This iteration retains the original application and introduces a containerized Octane/FrankenPHP production path with Caddy and blue-green releases.

## Features

- Public question browsing and detail views; authenticated question and answer management.
- JWT registration, login, user profile and logout endpoints.
- Saved questions and a role-gated administration dashboard.
- Nuxt 4 interface, Pinia stores, Tailwind CSS and Vue Quill editor integration.
- Laravel Blade web routes alongside the JSON API.
- PostgreSQL persistence, Eloquent models and migrations; Swagger/OpenAPI annotations.
- Blue-green deployment scripts, separate proxy configurations, backend health check and Docker image publishing.

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | PHP 8.2+ (PHP 8.3 container), Laravel 12, Eloquent, Tymon JWT Auth, L5 Swagger, Octane 2.17, FrankenPHP |
| Frontend | Nuxt 4, Vue 3, TypeScript, Pinia 3, persisted-state plugin, Tailwind CSS, Vue Quill, Tom Select |
| Database | PostgreSQL 17 |
| Development | Docker Compose, Nginx, pgAdmin, PlantUML, PHPUnit |
| Deployment | GitHub Actions, Docker Hub, SSH/EC2, Caddy, blue-green releases |

## Architecture

```text
Browser
  ├── Nuxt / Vue / Pinia ── HTTP JSON / JWT ── Laravel API
  └── Laravel Blade pages ── session-based web routes
                                      │
                                  Eloquent
                                      │
                                  PostgreSQL
```

The primary entities are User, Question, Answer and Favorite. See the [ER diagram](uml/ERD.md), [class diagram](uml/ClassDiagram.puml) and [use-case diagram](uml/UseCaseDiagram.puml).

```text
LocalMindAPI-V2/
├── backend/
│   ├── app/Http/Controllers/Api/  # API controllers
│   ├── app/Http/Middleware/       # Authentication and roles
│   ├── app/Models/                # Eloquent entities
│   ├── database/migrations/       # Relational schema
│   ├── routes/                   # API and web routes
│   ├── resources/views/          # Blade UI
│   ├── storage/api-docs/          # Generated OpenAPI JSON
│   └── tests/                    # Laravel starter tests
├── frontend/
│   ├── app/pages/                 # Nuxt pages
│   ├── app/middleware/            # Navigation guards
│   ├── app/utils/api.ts           # API client
│   ├── stores/                   # Pinia state
│   └── types/                    # TypeScript types
├── nginx/                        # PHP-FPM/reverse proxy configs
├── caddy/                        # FrankenPHP release proxy
├── deploy-v2.sh                   # Active release workflow
├── deploy.sh                      # Earlier deployment variant
├── docker-compose.*.v2.yml        # Backend/frontend release colors
├── uml/                          # Architecture diagrams
├── docker-compose.yml            # Local development
└── .github/workflows/deploy.yml   # Image build and deployment
```

## Local development

Prerequisites: Git, Docker Engine and Compose v2. The local development Compose configuration still uses the original PHP-FPM/Nginx stack (not Octane); the production V2 path is separate. Use an isolated development database and local-only credentials.

```bash
git clone https://github.com/Badr-Eddine-Slaoui/LocalMindAPI-V2.git
cd LocalMindAPI-V2
cp .env.example .env
cp .env.laravel.example backend/.env
cp .env.nuxt.example frontend/.env
```

Set the root mount paths (`LOCAL_PATH`, `FRONTEND_PATH`, `PUML_PATH`) to the appropriate repository directories and configure local ports. In the backend environment, set PostgreSQL connection details to the Compose database service and match them to the root configuration. In the frontend environment, set `NUXT_PUBLIC_API_BASE` to a browser-reachable HTTP API URL ending in `/api` (for example, `http://localhost:8080/api` if that is your configured Nginx port). The default internal FastCGI address is not a browser HTTP endpoint.

```bash
docker compose up -d postgres
docker compose build app nuxt
docker compose run --rm app composer install
docker compose run --rm app php artisan key:generate
docker compose run --rm app php artisan jwt:secret
docker compose run --rm app php artisan migrate
docker compose run --rm nuxt npm ci
docker compose up -d
docker compose ps
```

Use the frontend host port configured by `NUXT_PORT`. The Laravel web/API service is accessible through `PHP_PORT`. For API discovery, use the tracked [OpenAPI JSON](backend/storage/api-docs/api-docs.json) and `php artisan route:list` in the app container. If using different origins, verify the API's CORS configuration and test authentication and write requests.

**Configuration safety:** Keep real environment files and JWT secrets outside version control; verify ignore rules for both application directories and the deployment-specific environment files. Use a local development environment rather than sending credentials to a deployed service. Do not use production credentials in these commands.

## API overview

Paths below are relative to `/api`.

| Area | Routes | Access |
|---|---|---|
| Authentication | POST /register, POST /login | Guest |
| Session | GET /me, POST /logout | Authenticated |
| Questions | GET /questions, GET /questions/{question} | Public |
| Question changes | POST /questions, PUT/PATCH /questions/{question}, DELETE /questions/{question} | Authenticated; record ownership must be enforced |
| Favorites | GET /favorites, POST/DELETE /favorites/{question} | Authenticated |
| Answers | POST /answers/{question}, PUT/DELETE /answers/{answer} | Authenticated; record ownership must be enforced |
| Admin | GET /admin | Admin |
| Health | GET /health | Public liveness endpoint |

## Verification and maintenance

Suggested non-production checks:

```bash
docker compose exec app php artisan route:list
docker compose exec app php artisan test
docker compose exec nuxt npm run build
```

The repository contains Laravel starter tests; targeted authorization, API-contract, frontend and integration checks are recommended. The documentation update is based on static review of routes, selected controllers, migrations, dependency manifests, frontend auth/API integration, and deployment files; it does not certify runtime behavior or security.

## Audit priorities

| Priority | Area | Recommended follow-up |
|---|---|---|
| High | Access control | Add record-level authorization policies and negative tests for cross-user operations. Check that public response fields expose only intended profile attributes. |
| Medium | Question detail retrieval | Test that each requested question ID returns the correct bound resource. |
| Medium | Favorites | Enforce a unique user/question pair and make add/remove behavior idempotent. |
| Medium | API pagination | Paginate question lists and avoid loading unnecessary nested data. |
| Medium | Browser routing/auth | Test middleware on client navigation, token expiry, and 401/403 handling; maintain server-side enforcement. |
| Medium | Development configuration | Validate browser-accessible API configuration, environment exclusions and reproducible setup in a clean checkout. |
| High | Release switching | Test partial switch failures and rollback; ensure the proxy always has a healthy upstream while switching. |
| High | Health checks | Add dependency-aware readiness checks and recheck after migration/optimization. |
| Medium | Worker lifecycle | Verify Octane worker state across requests; pin the production base image and test long-running worker behavior. |
| Medium | Migration compatibility | Use backward-compatible schema changes while both versions coexist; retain a recoverable previous release. |

## V2 release architecture

```text
GitHub Actions (main push)
  → Build SHA-tagged backend and frontend images
  → Push Docker Hub images
  → SSH deployment
  → Start inactive blue/green release
  → Probe frontend and backend
  → Run Laravel migrations and optimization
  → Switch Caddy routes to new release
  → Retire previous containers
```

The active workflow uses `backend/Dockerfile.prod.v2`, `deploy-v2.sh`, the V2 blue/green Compose files and Caddy. Octane serves Laravel over HTTP in the FrankenPHP container. Separate legacy PHP-FPM/Nginx release files are retained. `GET /api/health` returns a simple status response, not database readiness.

Blue-green deployment is an intended availability improvement, not a verified zero-downtime guarantee. The release scripts manage Docker network aliases, database migrations and cleanup. Review them in a staging environment first. Do not run production deployment scripts as a local setup command.

The earlier [LocalMindAPI](https://github.com/Badr-Eddine-Slaoui/LocalMindAPI) repository contains the original implementation.

## License

The backend Composer manifest retains the Laravel skeleton's MIT declaration. No standalone repository-level license file was found. This README does not assign or change the project's license; confirm licensing and third-party terms with the owner before redistributing any code or assets.

## Author

Badr Eddine Slaoui — full-stack development and software engineering portfolio.
