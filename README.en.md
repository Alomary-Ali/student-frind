# Student Success Platform | Rafiq Al-Talib

<p align="center"><strong>A university-focused platform supporting students across academic progress, personal productivity, skills development, and career readiness.</strong></p>

<p align="center"><a href="README.md">النسخة العربية</a></p>

<p align="center">
<img src="https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white" alt="PHP 8.2+">
<img src="https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white" alt="Laravel 12">
<img src="https://img.shields.io/badge/Architecture-Modular%20DDD-243B7C" alt="Modular DDD">
<img src="https://img.shields.io/badge/Tests-PHPUnit%2011-6C9F2E" alt="PHPUnit 11">
<img src="https://img.shields.io/badge/License-Proprietary-64748b" alt="Proprietary">
</p>

---

## 1. Overview

**Student Success Platform (Rafiq Al-Talib)** is a university-oriented platform intended to provide a connected digital environment for students to follow their academic journey, organize their work, develop skills, and prepare for professional life. The project also contains domains intended to support university services and student-success insights.

This repository contains a Laravel 12 application, web interfaces built with Blade, Vite, and Tailwind CSS, and API endpoints defined within selected modules.

> **Implementation status:** The presence of a module, route, or service in source code does not automatically mean that it is complete or production-ready. Module maturity varies. Verify implementation and tests before describing a capability as complete.

## 2. Product domains

The repository registers 14 modules/domains:

| Module | Domain |
| --- | --- |
| Shared | Users, authentication, and shared application services |
| Academic | Student records, academic progress, courses, enrollment, and grades |
| Productivity | Tasks, goals, reminders, and calendar |
| Guidance | Academic guidance and advising |
| Skills | Skills and skill development |
| CareerProfile | Professional profile and experience |
| Opportunities | Employment and training opportunities |
| Community | Student community and engagement |
| Analytics | Analytics and performance indicators |
| Administration | Administration and permissions |
| UI | Interface components and design-system foundations |
| Career | Career development and readiness |
| Notifications | Application notifications |
| StudentServices | Student services, documents, knowledge, and the smart assistant |

This is an inventory of domains present in the repository, not a claim that every module is complete or available to end users.

### Main product areas

- **Academic journey:** student information, courses, plans, enrollment, grades, and progress.
- **Personal productivity:** tasks, goals, reminders, calendar, assignments, exams, and projects.
- **Career development:** professional profiles, skills, CV-related workflows, interview preparation, and opportunities.
- **Student services:** service catalog, requests, documents, knowledge base, and FAQs.
- **Smart assistant:** conversations, history, suggestions, and a configurable OpenAI integration.
- **Notifications:** application notifications connected to events and service workflows.
- **Analytics, administration, and community:** separate domains in the modular design, with implementation maturity varying by area.

## 3. Architecture and design

The project follows a **Modular Monolith** approach and applies **Domain-Driven Design (DDD)** principles to separate responsibilities into layers.

```text
src/Modules/{Module}/
├── Domain/          Entities, ValueObjects, Events, Contracts
├── Application/     UseCases, Commands, Queries, DTOs
├── Infrastructure/  Persistence, Repositories, Integrations
├── Presentation/    Controllers, Requests, Resources, Routes
└── Tests/           Unit, Feature, Integration
```

Core principles:
- Keep domain logic as independent as practical from Laravel and Eloquent.
- Place application use cases in the Application layer.
- Isolate database and external-service details in Infrastructure.
- Use contracts and events for inter-module communication.
- Record architectural decisions and module-boundary rules.

See the [architecture overview](docs/architecture/overview.md) and [architecture decision records](docs/adr/).

## 4. Technology stack

| Layer | Technology |
| --- | --- |
| Server language | PHP 8.2+ |
| Framework | Laravel 12 |
| Target database | MySQL 8.0+, with SQLite configured for PHPUnit |
| Authentication and API | Laravel Sanctum |
| Web interface | Laravel Blade |
| Asset build tooling | Vite 7 |
| CSS framework | Tailwind CSS 4 |
| AI integration | OpenAI API through openai-php/laravel |
| PDF generation | barryvdh/laravel-dompdf |
| Testing | PHPUnit 11 |
| Code style | Laravel Pint |
| Static analysis | PHPStan |

Exact dependency versions are recorded in composer.lock and package-lock.json.

## 5. Requirements

- PHP matching the ^8.2 constraint.
- Composer 2.x.
- Node.js and npm compatible with the installed Vite toolchain.
- MySQL 8.0+ for the target database environment, or the database configured locally.
- Environment variables required by external services when their features are used, such as an OpenAI API key.

Production deployments may require additional services such as Redis and a queue worker, depending on deployment configuration. See the [production deployment guide](docs/deployment/production.md).

## 6. Local setup

1. Clone the repository:

```bash
git clone https://github.com/Alomary-Ali/student-frind.git
cd student-frind
```

2. Install dependencies:

```bash
composer install
npm install
```

3. Create the environment file and application key:

```bash
cp .env.example .env
php artisan key:generate
```

4. Configure database access and required services in the environment file.

5. Run database migrations:

```bash
php artisan migrate
```

6. Start Laravel and Vite in separate terminals:

```bash
php artisan serve
npm run dev
```

Build frontend assets:

```bash
npm run build
```

Never commit the environment file, API keys, or service secrets.

## 7. Tests and code quality

Run the test suite:

```bash
php artisan test
./vendor/bin/phpunit
```

Run selected suites:

```bash
./vendor/bin/phpunit --testsuite=StudentServices-Unit
./vendor/bin/phpunit --testsuite=Career-Unit
```

Check code style, static analysis, and Composer dependencies:

```bash
./vendor/bin/pint --test
./vendor/bin/phpstan analyse --memory-limit=512M
composer audit
```

The CI workflow in .github/workflows/ci.yml defines gates for Pint, PHPStan, PHPUnit, coverage, dependency security, and additional repository checks. Listing these commands does not mean they have been executed or passed for the latest commit.

## 8. API and route organization

Some modules define API routes inside their own presentation directories rather than relying on one central API routes file. Examples include:

- Authentication and registration endpoints in the Shared module.
- Academic API endpoints under the /api/v1/academic prefix, including routes protected by Sanctum.
- Student Services web routes under /student-services, with student-specific routes protected by authentication and role middleware.

Inspect route files under src/Modules/*/Presentation/ for exact endpoints, middleware, and validation rules.

## 9. Repository structure

```text
app/                    Laravel integration and service providers
bootstrap/              Application bootstrap
config/                 Laravel configuration
database/               Migrations, factories, and seeders
docs/                   Architecture and engineering documentation
resources/css/          Stylesheets
resources/js/           JavaScript and Vite bootstrap
resources/views/        Blade templates
routes/                 Core application routes
src/Modules/            Modular domain modules
tests/                  Shared test suites
```

## 10. Engineering documentation

- [Architecture](docs/architecture/overview.md)
- [Architecture decision records](docs/adr/)
- [API standards](docs/api/standards.md)
- [Coding rules](docs/engineering/coding-rules.md)
- [Database rules](docs/engineering/database-rules.md)
- [Security rules](docs/engineering/security-rules.md)
- [Test strategy](docs/testing/test-strategy.md)
- [Design system](docs/design-system/)
- [Deployment guide](docs/deployment/production.md)

Contributors and coding agents should also read [AGENTS.md](AGENTS.md), [AI_INSTRUCTIONS.md](AI_INSTRUCTIONS.md), and [ENGINEERING_RULEBOOK.md](ENGINEERING_RULEBOOK.md) before making engineering changes.

## 11. Contributing

1. Understand the module boundary before changing it.
2. Read the relevant engineering rules and architecture decisions.
3. Avoid bypassing contracts or domain layers to access another module's internals.
4. Add or update tests when behavior changes.
5. Update documentation when user workflows, contracts, or architecture decisions change.
6. Clearly state what was implemented and what was verified in each pull request.

## 12. Security and privacy

- Never commit environment files, API keys, credentials, or real student data.
- Set APP_DEBUG=false in production.
- Apply appropriate authentication and authorization to each route.
- Report vulnerabilities privately to the repository owner instead of publishing details in public issues.

## 13. License

The `composer.json` file declares the project license as `proprietary`. However, this repository does not contain a root-level `LICENSE` file, so GitHub does not identify a published repository license. For licensing or reuse permissions, contact the project owner before using, redistributing, or creating derivative works.

---

<p align="center"><strong>Rafiq Al-Talib</strong><br><sub>Supporting the student's academic and professional journey.</sub></p>
