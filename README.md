# Dom's Aquatics 🪸

A live coral e-commerce platform built as a portfolio project to explore modern full-stack development with PHP/Symfony, Vue/Nuxt, PostgreSQL, and Docker.

> ⚠️ **Status:** Early development. This project is being built in public, step by step, as a learning exercise.

## What This Project Is

A real-world e-commerce platform designed for the unique challenges of selling **live aquatic livestock** online:

- Each coral frag is a **unique, one-of-a-kind item** (not standard SKU-based inventory)
- **Live arrival guarantee** workflows (claims, photo evidence, all refunds reviewed by admin before being issued)
- **Overnight shipping** logistics with heat/cool pack calculations
- Rich product photography and care information

This is also a portfolio project, so it's being built to demonstrate:

- Domain-Driven Design in a non-trivial business domain
- Clean architecture with Symfony 7 + API Platform
- Modern frontend with Nuxt 3 + TypeScript
- Containerized development with Docker Compose
- CI/CD with GitHub Actions
- Architectural Decision Records (ADRs) for transparent decision-making

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.3, Symfony 7, API Platform, Doctrine ORM |
| Frontend | Nuxt 3, Vue 3, TypeScript, Tailwind CSS, Pinia |
| Database | PostgreSQL 16 |
| Cache / Queue | Redis |
| Web Server | Nginx |
| Containerization | Docker + Docker Compose |
| CI/CD | GitHub Actions |
| Payments | Stripe (planned) |

## Repository Structure

```
doms-aquatics/
├── backend/          Symfony API (coming soon)
├── frontend/         Nuxt 3 storefront (coming soon)
├── docker/
│   ├── nginx/        Nginx vhost config
│   └── php/          PHP-FPM Dockerfile
├── docs/
│   └── adr/          Architecture Decision Records
├── .env.example      Template for local environment variables
├── .gitignore
├── compose.yaml      Docker Compose dev stack
├── LICENSE
└── README.md
```

## Architecture Decisions

All major technical decisions are documented as ADRs in [`docs/adr/`](./docs/adr/).

- [ADR-0001: Monorepo Structure](./docs/adr/0001-monorepo-structure.md)

## Getting Started

### Prerequisites

- [Docker](https://www.docker.com/) 24+ with Docker Compose v2
- Git
- A POSIX shell (Linux, macOS, or WSL2 on Windows)

Ports `8080`, `5432`, `6379`, `1025`, and `8025` must be free on your host.

### First-time setup

```bash
git clone git@github.com:capn-dom/doms-aquatics.git
cd doms-aquatics
cp .env.example .env
docker compose up -d --build
```

The first build takes a few minutes (pulling images and compiling PHP extensions). Subsequent starts are near-instant.

### Verify the stack

```bash
docker compose ps                          # all services should be Up
curl -i http://localhost:8080              # nginx + php-fpm (404 expected until Symfony is installed)
docker compose exec redis redis-cli ping   # → PONG
```

### Service URLs & ports

| Service   | URL / Host port            | Notes                                    |
|-----------|----------------------------|------------------------------------------|
| App       | http://localhost:8080      | Nginx → PHP-FPM                          |
| Postgres  | `localhost:5432`           | User/db/password from `.env`             |
| Redis     | `localhost:6379`           |                                          |
| MailHog   | http://localhost:8025      | Catches all outbound mail in dev (SMTP on `1025`) |

### Common commands

```bash
docker compose up -d              # start the stack
docker compose down               # stop containers (data preserved)
docker compose down -v            # stop AND wipe Postgres/Redis volumes (full reset)
docker compose logs -f php        # tail logs for one service
docker compose exec php sh        # shell inside the PHP container
docker compose build php          # rebuild only the PHP image after Dockerfile changes
```

### Inside vs. outside the container

When connecting from **inside a container** (e.g. Symfony's `DATABASE_URL`), use the service name: `postgres`, `redis`, `mailhog`.
When connecting from **your host machine** (e.g. DBeaver, TablePlus), use `localhost` with the published port.

## Roadmap

- [x] Project scaffolding & repository setup
- [x] Docker Compose development environment
- [ ] Domain model design (Coral, Frag, Order, Shipment)
- [ ] Symfony 7 + API Platform backend skeleton
- [ ] Nuxt 3 frontend skeleton
- [ ] Catalog browsing
- [ ] Cart & Stripe checkout
- [ ] Admin panel
- [ ] Live arrival guarantee workflow
- [ ] Production deployment

## License

[MIT](./LICENSE) — see the LICENSE file for details.

## Author

Built by [Dominic Di Modugno](https://github.com/capn-dom).