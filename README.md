# AquaSecure

![AquaSecure banner](docs/diagrams/banner.svg)

[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)](https://laravel.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Chart.js](https://img.shields.io/badge/Chart.js-4-FF6384?logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?logo=leaflet&logoColor=white)](https://leafletjs.com/)
[![GitHub Actions](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)](.github/workflows/ci.yml)
[![Stripe](https://img.shields.io/badge/Stripe-Test_mode-635BFF?logo=stripe&logoColor=white)](https://stripe.com/)

**AquaSecure** is a Laravel web application for public water-service monitoring. It gives citizens a transparent view of water quality, drought restrictions, scheduled cuts, infrastructure, and improvement projects. It also gives water-service staff a back office for incident management, quality control, drought operations, and project funding.

The application interface is in French. The repository documentation is in English.

## Table of contents

- [Project overview](#project-overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Database design](#database-design)
- [Installation and setup](#installation-and-setup)
- [Project structure](#project-structure)
- [Team and contributions](#team-and-contributions)
- [Testing](#testing)
- [Future improvements](#future-improvements)

## Project overview

**Problem.** Citizens and water-service teams often lack one shared place for water-quality results, incident reports, drought restrictions, and network projects.

**Objective.** AquaSecure centralizes this information. Citizens can read public data, report incidents, subscribe to zone alerts, and fund projects. Staff can manage incidents, quality, drought, infrastructure, and projects from a secure back office.

**Users.**

- Citizens: read public data, report incidents, track reports, subscribe to alerts, donate to projects.
- Managers and administrators: operate the back office.
- Administrators: also manage staff accounts.

**What makes it useful.** The same application serves a public portal, a citizen space, and an operations back office. It combines operational data with charts, maps, PDF and Excel exports, and optional AI assistance.

## Features

### Public portal

- Home page with water-quality summaries by zone, active restrictions, upcoming cuts, projects, and recent incidents.
- Public water-quality pages by zone.
- Public drought pages with restrictions and scheduled cuts.
- Public infrastructure map and detail pages.
- Public project list and detail pages.
- Public incident tracking by reference.
- Project assistant endpoint for project questions.

### Citizen space

- Registration and login with email verification.
- Optional two-factor authentication.
- Incident reporting with photo upload and comments.
- Writing assistance for incident reports.
- Incident feedback and complaint workflow.
- Alert subscriptions by zone and alert type.
- Simulated project donations through Stripe Checkout in test mode.

### Back office

- Role-based dashboard with KPIs, charts, and recent incidents.
- Incident lifecycle management, assignment, comments, photos, map, and indicators.
- AI-assisted detection of similar incidents, with manager review.
- Complaint and citizen satisfaction management.
- Water-quality thresholds, samples, parameters, alerts, planification calendar, and zone assignment.
- Water-level, consumption, restriction, and scheduled-cut management.
- Consumption forecasting with Holt-Winters.
- Infrastructure, maintenance, and zone management with risk scoring.
- Project, phase, contractor, funding, and document management.
- Project PDF report and audit trail.
- Staff account management for administrators.
- PDF, Excel, and CSV exports.

### Security and platform features

- Three roles: citizen, manager, administrator.
- Server-side role checks and active-account checks.
- Private file storage served by controllers.
- Throttled sensitive endpoints.
- MySQL-only test guard.
- GitHub Actions CI pipeline.

### AI and integrations

- Optional Groq confirmation for incident similarity, disabled by default.
- Local Ollama support for the project assistant and writing assistance.
- Deterministic fallback when AI services are unavailable.
- Stripe Checkout in test mode only. Live keys are refused.
- Leaflet maps and Chart.js charts.

## Screenshots

### Public portal

| Home | Water quality |
|---|---|
| ![Home page](docs/screenshots/01-home.png) | ![Public water quality](docs/screenshots/03-public-quality.png) |

| Drought | Projects |
|---|---|
| ![Public drought page](docs/screenshots/04-public-drought.png) | ![Public projects](docs/screenshots/05-public-projects.png) |

| Project detail | Incident tracking |
|---|---|
| ![Project detail](docs/screenshots/06-project-detail.png) | ![Incident tracking](docs/screenshots/07-incident-track.png) |

### Citizen space

| Citizen dashboard | Report an incident |
|---|---|
| ![Citizen dashboard](docs/screenshots/08-citizen-dashboard.png) | ![Incident report form](docs/screenshots/09-incident-report.png) |

| Alert subscriptions | Login |
|---|---|
| ![Alert subscriptions](docs/screenshots/10-citizen-alerts.png) | ![Login page](docs/screenshots/02-login.png) |

### Back office

| Dashboard | Incidents |
|---|---|
| ![Back-office dashboard](docs/screenshots/11-back-dashboard.png) | ![Incident list](docs/screenshots/12-back-incidents.png) |

| Incident detail | Incident map |
|---|---|
| ![Incident detail](docs/screenshots/13-back-incident-detail.png) | ![Incident map](docs/screenshots/14-back-incident-map.png) |

| Projects | Project detail |
|---|---|
| ![Project list](docs/screenshots/15-back-projects.png) | ![Project detail back office](docs/screenshots/16-back-project-detail.png) |

| Quality | Drought operations |
|---|---|
| ![Quality samples](docs/screenshots/17-back-quality.png) | ![Consumption readings](docs/screenshots/18-back-drought.png) |

| Zones | Mobile home |
|---|---|
| ![Zones](docs/screenshots/19-back-zones.png) | ![Mobile home](docs/screenshots/20-mobile-home.png) |

## Technology stack

### Backend

- PHP 8.2+
- Laravel 12
- Laravel Breeze authentication
- Laravel queues, cache, and sessions on database
- Dompdf for PDF generation
- Maatwebsite Excel for Excel and CSV exports
- Endroid QR Code
- Stripe PHP SDK

### Frontend

- Blade templates
- Tailwind CSS 4
- Alpine.js
- Vite 7
- Chart.js
- Leaflet
- Axios

### Database

- MySQL 8 only
- InnoDB tables with foreign keys
- Eloquent models and migrations

### Authentication and security

- Laravel Breeze
- Email verification
- Role middleware
- Google2FA two-factor authentication
- Throttling on sensitive routes

### Development tools and integrations

- Composer
- npm
- Laravel Pint
- PHPUnit
- Laravel Pail
- Laravel Sail configuration
- GitHub Actions
- Groq API, optional and disabled by default
- Ollama, optional local LLM

### Deployment and infrastructure

- `php artisan serve` for local development
- GitHub Actions CI on push and pull request
- MySQL service container in CI
- No production deployment configuration is included in this repository

## Architecture

```mermaid
flowchart LR
    Browser[Browser] -->|HTTP| Laravel[Laravel 12 application]
    Laravel -->|Eloquent| MySQL[(MySQL 8)]
    Laravel -->|Blade and Vite assets| Frontend[Tailwind CSS 4, Alpine.js, Chart.js, Leaflet]
    Laravel -. optional .-> Groq[Groq API]
    Laravel -. optional local .-> Ollama[Ollama local LLM]
    Laravel -. test mode only .-> Stripe[Stripe Checkout]
```

### Simplified request lifecycle

1. The browser sends a request to a Laravel route.
2. Middleware handles authentication, roles, verification, and throttling.
3. The controller calls services and Eloquent models.
4. MySQL returns the data.
5. Blade renders the response with compiled Vite assets.

## Database design

The database is relational and MySQL-only. Main entities include users, zones, infrastructures, maintenances, incidents, incident photos, comments, status history, similarities, feedback, quality thresholds, water-quality samples, parameters and alerts, quality planification, zone assignments, water levels, consumption readings, forecasts, restrictions, scheduled cuts, alert subscriptions, contractors, projects, phases, fundings, documents, audit events, and reports.

```mermaid
erDiagram
    users ||--o{ incidents : "reports"
    users ||--o{ reports : "owns"
    users ||--o{ projects : "manages"
    zones ||--o{ infrastructures : "contains"
    zones ||--o{ incidents : "located in"
    zones ||--o{ water_quality_samples : "sampled in"
    zones ||--o{ water_levels : "measured in"
    zones ||--o{ consumption_readings : "consumed in"
    zones ||--o{ restrictions : "applies to"
    zones ||--o{ scheduled_cuts : "affects"
    zones ||--o{ projects : "hosts"
    infrastructures ||--o{ maintenances : "maintained"
    infrastructures ||--o{ incidents : "linked to"
    incidents ||--o{ incident_photos : "has"
    incidents ||--o{ incident_comments : "has"
    incidents ||--o{ incident_status_histories : "tracks"
    incidents ||--o{ incident_similarities : "compares"
    incidents ||--o{ incident_feedbacks : "receives"
    water_quality_samples ||--o{ water_quality_parameters : "measures"
    water_quality_samples ||--o{ water_quality_alerts : "triggers"
    contractors ||--o{ project_phases : "executes"
    projects ||--o{ project_phases : "divided into"
    projects ||--o{ fundings : "funded by"
    projects ||--o{ project_documents : "stores"
    projects ||--o{ audit_events : "audited by"
```

The full schema is defined in the migrations under `database/migrations`.

## Installation and setup

### Prerequisites

- PHP 8.2 or newer with `pdo_mysql`, `mbstring`, `openssl`, and `fileinfo`.
- Composer.
- Node.js and npm.
- MySQL 8. SQLite is not supported.

### Steps

1. Clone the repository.

   ```bash
   git clone https://github.com/AlaaBenJeddi29/Esprit_5TWIN6_5Bytes.git
   cd Esprit_5TWIN6_5Bytes
   ```

2. Install PHP dependencies.

   ```bash
   composer install
   ```

3. Create the environment file.

   ```bash
   cp .env.example .env
   ```

   Edit `.env` and set the MySQL credentials. The default development database name is `aquasecure`.

4. Create the database.

   ```sql
   CREATE DATABASE aquasecure CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

5. Generate the application key.

   ```bash
   php artisan key:generate
   ```

6. Run migrations.

   ```bash
   php artisan migrate
   ```

7. Install frontend dependencies and build assets.

   ```bash
   npm install
   npm run build
   ```

8. Optional demo data. Configure the demo variables in `.env` first, then run:

   ```bash
   php artisan db:seed --class=DemoUsersSeeder
   php artisan db:seed --class=DemoDataSeeder
   ```

   `DemoUsersSeeder` requires `AQUASECURE_DEMO_PASSWORD` and the three `AQUASECURE_DEMO_*_EMAIL` values. `DemoDataSeeder` requires an existing manager or administrator.

9. Start the application.

   ```bash
   php artisan serve
   ```

   Open `http://127.0.0.1:8000`.

No `php artisan storage:link` is needed. Private files are served by controllers.

### Optional AI and payment configuration

- Groq similarity confirmation is disabled by default. Set `INCIDENT_SIMILARITY_AI_ENABLED=true` and `GROQ_API_KEY` to enable it.
- Ollama is optional. Install it locally and run `ollama serve` and `ollama pull llama3.2`.
- Stripe is test mode only. Use test keys. Live keys are refused by the code.

## Project structure

```text
app/
  Http/Controllers/   Front, back, and API controllers
  Models/             Eloquent models grouped by module
  Services/           Business logic, AI, forecasting, payments
  Policies/           Authorization policies
database/
  migrations/         Additive MySQL schema
  seeders/            Demo and test data seeders
resources/
  views/              Blade templates for front and back office
  css/, js/           Vite entry points
routes/
  web.php             Main application routes
  auth.php            Authentication routes
tests/                PHPUnit tests
docs/
  screenshots/        Application screenshots
  diagrams/           Banner and diagrams
.github/workflows/    CI pipeline
```

## Team and contributions

This is a collaborative university project. The team members below are taken from the Git history. Focus areas are inferred from commit messages and branch names. I have not attributed other contributors' work to myself.

| Contributor | GitHub handle | Focus areas |
|---|---|---|
| Alaa Ben Jeddi | `@AlaaBenJeddi29` | Overall integration, authentication and user management, CI, project and funding management, Stripe donations, Ollama integration, pagination, dashboard charts, test stabilization |
| Nouha Attafi | `@nouha-attafi` | Incidents, AI similarity, citizen feedback and complaints, incident dashboard, map, and indicators |
| Mariem Aouadi | `@mariemaouadi25` | Infrastructure, zones, risk scoring, cost forecast, PDF reports |
| Haider Adolfo | `@haideradolfo` | Drought management, exports, Holt-Winters forecasting, email subscriptions |
| Achraf Ben Mouelli | `@AchrafBENMOUELLI` | Water quality, sampling, alerts, planification, reports, analysis |

The main development branches were `gestiondequalite`, `gestiondesincidents`, `gestioninfrastructure`, `gestionsecheresse`, and `gestiondeprojet`. They were merged into `main`.

My contribution is the integration and stabilization work listed for `@AlaaBenJeddi29`, including the CI pipeline, authentication and user management, project funding with Stripe, and the local AI integration.

## Testing

Tests use a dedicated MySQL database named `aquasecure_test`. The test configuration is forced in `phpunit.xml`.

1. Create the test database once.

   ```sql
   CREATE DATABASE aquasecure_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

2. Clear cached config and run the tests.

   ```bash
   php artisan config:clear
   php artisan test
   ```

`RefreshDatabase` recreates the schema and clears `aquasecure_test` on every run. Never point tests at the development database.

### CI

GitHub Actions runs on push and pull request to `main` and `gestion*` branches. The workflow installs dependencies, builds assets, runs migrations, lints PHP, and runs the test suite against MySQL 8.

## Future improvements

These are not implemented yet:

- Send real email notifications for alert subscriptions. The current UI states that no email is sent.
- Add more feature tests for the front office and back office workflows.
- Add a production deployment guide and environment hardening notes.
- Add a dedicated license file if the project is published publicly.
- Add localization beyond French.
- Add caching and queue-worker guidance for larger datasets.

## License

The repository does not include a dedicated license file. The Laravel framework is MIT-licensed. Add a license file before publishing the project as open source.
