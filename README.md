# The CRM

A Laravel CRM application built on top of the official Laravel Livewire starter kit. It tracks companies, contacts, deals and remittances, and layers role-based sales/compliance workflow, e-signature handling, GDPR tooling and an AI chat assistant on top of Laravel's standard auth stack.

## What it does

- **Contacts & companies**: CRUD pages, import from spreadsheet (`maatwebsite/excel`), many-to-many links between companies, contacts and deals, activity logging.
- **Deals kanban**: deals move through `doc sent → doc signed → compliant → ready for payment → paid`, with a terminal `lost` stage. Stage config lives in `config/deals.php` and `app/Enums/DealStage.php`. Permissions are enforced by `app/Policies/DealPolicy.php`: sales see only their own deals and cannot move them past `compliant`; compliance can see and move every deal; admins have full access.
- **Remittances**: per-contact/company payment records (amount, margin, hours, rate, week, invoice, batch, compliance flag) with a Livewire table and a report view.
- **Email designer**: saved email templates with a builder UI, attachments, per-template internal-company selection and deal email logging.
- **AI assistant**: a chat endpoint (`POST /ai/assistant`, throttled) backed by a small intent system in `app/Services/Ai/ChatBot/Intents` for deal/contact lookups, summaries and reports. Provider defaults to Gemini in `config/ai.php`.
- **GDPR**: self-service data export requests, downloadable exports, retention/anonymisation commands and an admin dashboard (`/admin/gdpr`, guarded by `can:manage-gdpr`).
- **Integrations**: two `nwidart/laravel-modules` modules — `Signable` (envelope sending plus a signed webhook at `POST /api/webhooks/signable`) and `MyDigitalAccounts` (Sanctum-protected `api/v1/mydigitalaccounts` resource).
- **Auth**: Laravel Fortify (login, registration, email verification, password reset/confirmation, 2FA), Sanctum tokens, Spatie roles/permissions, teams, profiles and notification preferences.

## Stack

PHP 8.3+, Laravel 13, Livewire 4, Flux UI, Tailwind CSS 4, Alpine.js, Vite 8; MySQL 8.4 by default (SQLite is documented for local use); Pest 4 + Pint; Laravel Sail for Docker.

## Repo layout

- `app/` — controllers, models, Livewire components, policies, services, jobs, commands, enums.
- `Modules/Signable/`, `Modules/MyDigitalAccounts/` — feature modules (separate routes, config, migrations, tests).
- `resources/views/` — Blade views, Livewire components, email templates, vendor overrides.
- `database/migrations/` (51 migrations), `database/seeders/` — schema and demo data.
- `routes/` — `web.php`, `settings.php`, `api.php`, `simulation.php` (dev-only helpers).
- `deal-stage-simulator/` — Python/Selenium tool that drives several browser accounts at once to verify deal-stage transitions and role permissions; it has its own detailed README.
- `tests/` — Pest feature/unit tests; `stubs/nwidart-stubs/` — module scaffolding stubs.

## Requirements & setup

1. PHP 8.3+ with Composer, Node/npm, and MySQL 8.4 (or SQLite locally). Docker + Laravel Sail is optional (`compose.yaml`).
2. `composer install`, then copy `.env.example` to `.env` and run `php artisan key:generate`.
3. Configure `DB_*` in `.env` (defaults to MySQL database `crm`) and any integration credentials you actually need (Signable, MyDigitalAccounts, Mailtrap, AI provider).
4. `php artisan migrate --seed` (seeders create roles, permissions, an admin, team and demo companies/contacts/deals).
5. `npm install && npm run build`.
6. `composer dev` starts the web server, queue listener and Vite together, or run `php artisan serve`, `php artisan queue:listen` and `npm run dev` separately. `QUEUE_CONNECTION=database` expects a queue worker and the `jobs` table.

## Tests & tooling

`composer test` runs Pint in check mode plus `php artisan test`. `composer lint` applies Pint. Browser simulation scripts (`npm run simulate`, `npm run simulate:headless`) require Chrome.

## Status / limitations

- No root README existed in the repository; this draft is derived from the source files. Composer's package name is still `laravel/livewire-starter-kit`.
- Several nav pages are static views wired with `Route::view()` (`reports`, `contacts`, `teams`, `users`, `roles`, `permissions`) rather than full CRUD screens.
- `routes/api.php` is effectively empty; the only application API is the MyDigitalAccounts module plus the AI assistant web route.
- `/simulation/*` endpoints exist only outside production and create throwaway users for testing; keep them out of production config.
- External integrations need real credentials; without them the relevant features are inert.
- Known upstream bug: concurrent deal creation can lose form data under Livewire 4.3.1, so the simulator serialises creation (details in `deal-stage-simulator/README.md`).
