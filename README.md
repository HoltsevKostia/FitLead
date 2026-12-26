<h1 align="center">FitLead</h1>

<p align="center">
  <b>One workspace for personal trainers and their clients.</b><br>
  Programmes, workout logs, video reports and chat instead of messengers and spreadsheets.
</p>

<p align="center">
  <a href="https://holtsevkostia.github.io/#fitlead"><img src="https://img.shields.io/badge/Product_case-1c7c54?style=for-the-badge" alt="Product case"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#screens">Screens</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="#tests">Tests</a> ·
  <a href="#product-research">Product research</a>
</p>

<p align="center">
  <a href="https://github.com/HoltsevKostia/FitLead/actions/workflows/ci.yml"><img src="https://github.com/HoltsevKostia/FitLead/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI status"></a>
  <img src="https://img.shields.io/badge/.NET-8-512bd4" alt=".NET 8">
  <img src="https://img.shields.io/badge/Next.js-16-000000" alt="Next.js 16">
  <img src="https://img.shields.io/badge/PostgreSQL-database-4169e1" alt="PostgreSQL">
</p>

<p align="center">
  <img src="docs/images/fitlead-client.png" alt="Client page: programme, completed workouts, video report and measurements" width="900">
</p>

A trainer sees the client's programme, completed workouts, last video report and measurements on one page. This is my bachelor's project, a working MVP. Hosting is switched off, so there is no live demo.

## Features

| For the trainer | For the client |
|---|---|
| Own library of exercises, workouts and programmes | Programme split into weeks and days |
| Invitations by link | Account in the browser, nothing to install |
| Feedback on video reports | Workout log with difficulty and notes |
| Client page with progress and history | Measurements and progress photos |

Both sides have real-time chat and notifications, including browser push.

## Screens

| Video report | Trainer's dashboard |
|---|---|
| <img src="docs/images/fitlead-report.png" alt="Video report with a feedback form"> | <img src="docs/images/fitlead-dashboard.png" alt="Dashboard with clients, programmes and reports"> |

The interface is in Ukrainian. The screens are recreated from the client code and filled with invented data.

## Architecture

```mermaid
flowchart LR
  B[Browser] --> N[Next.js server]
  N --> A[ASP.NET Core API]
  B <-->|SignalR| A
  A --> P[(PostgreSQL)]
  B --> U[Uploadcare]
```

| Folder | What is inside |
|---|---|
| `FitLead/FitLead.Domain` | Entities, business rules, domain events |
| `FitLead/FitLead.Application` | Use cases: commands and queries through MediatR |
| `FitLead/FitLead.Infrastructure` | Database, identity, media, notifications |
| `FitLead/FitLead.Api` | Controllers, authentication, SignalR hubs |
| `client` | Next.js, React, TypeScript, Tailwind CSS |
| `docs` | Decisions, deployment, security, testing |

Some of the decisions:

- [Deletion in two steps](docs/adr/adr-0010-dry-run-confirm-delete-with-tokens.md), because an exercise may be used in many workouts
- [Integration tests first](docs/adr/adr-0015-integration-first-testing-strategy.md), on a real PostgreSQL database
- [HttpOnly cookies with CSRF protection](docs/adr/adr-0017-cookie-auth-antiforgery-spa-pattern.md)

## Run locally

You need .NET SDK 8, Node.js 22 and PostgreSQL.

1. Set the API settings, for example with `dotnet user-secrets` in `FitLead/FitLead.Api`. The API does not start without them:

   | Setting | Value |
   |---|---|
   | `ConnectionStrings:DefaultConnection` | PostgreSQL connection string |
   | `Jwt:RsaPrivateKeyPem`, `Jwt:RsaPublicKeyPem` | RSA key pair that signs the login tokens |
   | `Uploadcare:PublicKey`, `Uploadcare:SecretKey` | Keys of an Uploadcare project for photos and videos |

2. Create the database (needs the `dotnet-ef` tool) and start the API on `http://localhost:5178`:

   ```bash
   cd FitLead/FitLead.Api
   dotnet ef database update --project ../FitLead.Infrastructure
   dotnet run --launch-profile http
   ```

3. Put the same Uploadcare public key into `NEXT_PUBLIC_UPLOADCARE_PUBLIC_KEY` in `client/.env.local` and start the client on `http://localhost:3000`:

   ```bash
   cd client
   npm install
   npm run dev
   ```

## Tests

The tests start PostgreSQL in a container, so Docker must be running:

```bash
dotnet test tests/FitLead.IntegrationTests
```

They cover sign-in, invitations, programmes, workouts, chat, video reports, media and notifications.

## Product research

After the MVP I studied the market, competitors, acquisition channels, onboarding and metrics. The results are on my site: [FitLead case](https://holtsevkostia.github.io/#fitlead/market).
