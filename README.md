# Back-Office Management Platform

A full-stack internal management platform: a role-based REST API paired with an Angular dashboard for handling announcements, invoices, orders, expense reports, member requests and warnings.

## Architecture

```
API/                  # Express + PostgreSQL backend
├── src/config/        # Passport/JWT auth, middleware, route wiring
├── src/services/      # announcement, invoice, order, expense, request, warning, role, user
├── src/routes/        # REST endpoints per resource
├── src/migrations/    # Knex schema migrations
└── test/              # Jest + Supertest integration tests

website/pds_project/   # Angular frontend
└── src/app/components/  # dashboard, announcements, invoices, orders, reports, requests, warnings, login
```

## What it does

- **Authentication & roles** — JWT-based auth (Passport) with a role model gating what each user can see and do.
- **Announcements & warnings** — post and track organisation-wide notices.
- **Invoices & expenses** — record and report on financial movements, with PDF generation (`pdfkit`) for statements.
- **Orders & requests** — submit and track member requests through to resolution.
- **Scheduled jobs** — `node-cron` for recurring tasks; `nodemailer` for notification emails.
- **Angular dashboard** — a single-page app consuming the API, with a dedicated view per resource.

## Tech stack

**API:** Node.js · Express · Knex · PostgreSQL · Passport/JWT · Jest + Supertest
**Frontend:** Angular · TypeScript

## Running

```bash
# API
cd API
npm install
npm run test:reset   # apply migrations to the test database
npm start             # runs on the configured PORT

# Frontend
cd website/pds_project
npm install
ng serve
```

Environment variables (database connection, JWT secret, mail credentials) are read via `dotenv` — see `API/knexfile.js` for the expected connection config.

## Author

Guilherme Azeredo — [GitHub](https://github.com/azeredo-99) · [LinkedIn](https://www.linkedin.com/in/guilherme-azeredo-a11bb0254/)
