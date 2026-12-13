# AdminLTE

A Laravel 5.8 starter scaffold intended as a base for an AdminLTE admin panel. **Note:** this is an early-stage scaffold — the AdminLTE package and its admin UI have not actually been added yet. Only the default Laravel authentication scaffolding (login, registration, password reset) is present.

## Description

This repository started from the stock Laravel 5.8 project skeleton (`laravel new`) with Laravel's built-in auth scaffolding generated on top of it. The intent was to layer an AdminLTE-based admin panel on top of this foundation, but no AdminLTE views, assets or package dependency were ever added — so today this is effectively a vanilla Laravel 5.8 app with authentication wired up.

## Tech Stack

- PHP 7.1+
- Laravel 5.8
- Laravel Mix (asset bundling, via `webpack.mix.js`)
- MySQL/compatible database (via Eloquent, as configured in `.env`)
- Blade templates
- PHPUnit (test scaffolding)

## Features

- Default Laravel authentication: register, login, logout, password reset (`app/Http/Controllers/Auth`)
- Default Laravel routing, middleware and provider setup
- Laravel Mix configuration ready for frontend asset compilation
- No AdminLTE UI, admin dashboard, or admin-specific views yet — this is the planned next step for the project, not something already built

## Architecture Overview

- `app/Http/Controllers/Auth/` — Laravel's default authentication controllers
- `app/Http/Middleware/` — default HTTP middleware
- `app/Providers/` — Laravel service providers
- `routes/web.php` — currently just the default welcome route; admin/dashboard routes are not yet defined
- `resources/` — default Blade views (including `welcome.blade.php`) and asset sources
- `database/` — default migrations (users, password resets) and seeders
- `config/`, `bootstrap/`, `public/` — standard Laravel framework directories

## Getting Started

### Prerequisites

- PHP 7.1.3 or later
- Composer
- Node.js and npm (for Laravel Mix / frontend assets)
- A database server (MySQL or compatible)

### Setup

1. Clone the repository.
2. Install PHP dependencies:
   ```
   composer install
   ```
3. Copy the environment file and generate an application key:
   ```
   cp .env.example .env
   php artisan key:generate
   ```
4. Configure your database connection in `.env` (see Configuration below).
5. Run database migrations:
   ```
   php artisan migrate
   ```
6. Install frontend dependencies and build assets:
   ```
   npm install
   npm run dev
   ```
7. Serve the application:
   ```
   php artisan serve
   ```

## Configuration

Configuration is driven by a `.env` file (not committed; see `.env.example` for the full list of placeholder values). Key settings to update for your own environment:

- `APP_KEY` — generate with `php artisan key:generate`
- `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` — your own database connection details
- `MAIL_*` — mail driver settings, if you want password-reset emails to work

No real credentials are stored in this repository; `.env.example` only lists placeholder/blank values.

## Project Context

This repository is part of a personal portfolio. It is shared in its current, early state — a Laravel auth scaffold rather than a finished AdminLTE admin panel — to honestly reflect where the project was left off.

## Author

Sayed Abdul Azeem Zahed — eng.sazeem@gmail.com
