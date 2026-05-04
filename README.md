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
├── docs/
│   └── adr/          Architecture Decision Records
├── .gitignore
├── LICENSE
└── README.md
```

## Architecture Decisions

All major technical decisions are documented as ADRs in [`docs/adr/`](./docs/adr/).

- [ADR-0001: Monorepo Structure](./docs/adr/0001-monorepo-structure.md)

## Getting Started

> 🚧 Setup instructions will be added once the Docker Compose environment is in place.

## Roadmap

- [x] Project scaffolding & repository setup
- [ ] Docker Compose development environment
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