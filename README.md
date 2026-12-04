# FIFA World Cup 2018 — Sample Database App

Learning / portfolio project: a **Laravel 5.5** CRUD web app around a **sample MySQL database** for the **2018 FIFA World Cup**.

This is a historical coursework-style project (originally built ~2018–2019). It is **not** a production analytics platform and does **not** claim complete World Cup coverage or modern Laravel practices.

## What it does

Browse and manage sample records for:

| Area | List / browse | Create | Edit / delete |
| --- | --- | --- | --- |
| Matches | Yes (`/match`, `/filter`) | Yes | Yes |
| Players | Yes (`/player`) | Yes | Yes |
| Teams | Yes (`/team`) | Yes | **Not implemented** (routes removed in polish) |
| Stadiums | Yes (`/stadium`) | Yes | **Not implemented** (routes removed in polish) |

Home (`/` / `/home`) shows a few **hardcoded** 2018 highlights (final standings / awards text). Those panels are **not** loaded from the database.

## Stack

- PHP (composer requires `>=7.0`; Laravel **5.5.\***)
- Laravel 5.5, Blade views, Bootstrap Sass / Laravel Mix assets (prebuilt CSS/JS under `public/`)
- MySQL / MariaDB via the included dump `fifa2.sql`
- PHPUnit scaffold + a domain-oriented test class (`tests/Unit/FifaTest.php`) that expects the sample data to be loaded

## Sample database

The file [`fifa2.sql`](fifa2.sql) is a phpMyAdmin dump of database `fifa2` (MariaDB 10.1 / PHP 7.0 era).

**Approximate sample contents (as shipped):**

| Table | Rows in dump | Notes |
| --- | ---: | --- |
| `matches` | 11 | Selected group / knockout / final fixtures — **not** the full 2018 schedule |
| `players` | 13 | Small illustrative subset |
| `stadiums` | 12 | Host venues in the sample |
| `teams` | 8 | Small team subset |
| `users` | 0 | Table present; no seeded users |
| `migrations` | 6 | Records migrations that ran historically (see below) |

See [`docs/sample-database.md`](docs/sample-database.md) for import details and schema notes.

## Setup

### Requirements

- PHP 7.0–7.4 recommended for Laravel 5.5 (this app has **not** been verified on PHP 8+)
- Composer
- MySQL or MariaDB
- Optional: Node.js + npm **only** if you need to rebuild front-end assets (`npm run dev` / `npm run prod`)

### 1. Install PHP dependencies

```bash
composer install
```

### 2. Environment file

```bash
cp .env.example .env
php artisan key:generate
```

Edit `.env` so the database settings match your local MySQL user. Defaults in `.env.example` target database name `fifa2`.

### 3. Create the database and import the sample dump

```bash
mysql -u YOUR_USER -p -e "CREATE DATABASE fifa2 CHARACTER SET utf8 COLLATE utf8_unicode_ci;"
mysql -u YOUR_USER -p fifa2 < fifa2.sql
```

**Important:** `php artisan migrate` alone is **not** enough. This repo only ships Laravel’s default `users` / `password_resets` migrations. The domain tables (`matches`, `teams`, `players`, `stadiums`) and sample rows come from **`fifa2.sql`**.

`php artisan db:seed` currently does nothing useful (`DatabaseSeeder` is empty). Do not expect seeders to populate FIFA data.

### 4. Run the app

```bash
php artisan serve
```

Then open `http://127.0.0.1:8000` (or the host/port Artisan prints).

Document root for a full web server should be the `public/` directory.

### 5. Optional: rebuild assets

Compiled assets already exist under `public/css` and `public/js`. To rebuild:

```bash
npm install
npm run dev
```

## Migrations vs dump

| Source | What it provides |
| --- | --- |
| `database/migrations/*` | Only `users` and `password_resets` |
| `fifa2.sql` | Full schema used by the app + sample data + historical migration rows |

The dump’s `migrations` table references additional migration files (e.g. `create_matches_table`) that are **not** present in this repository. Treat **`fifa2.sql` as the source of truth** for local setup.

## Tests

```bash
# Requires a configured .env and the imported sample DB
vendor/bin/phpunit
```

`tests/Unit/FifaTest.php` asserts against sample counts/content (for example stadium count `12`) and hits a few HTTP routes. Tests will fail without the dump loaded.

## Project status / limitations (honest)

**Works (with Laravel 5.5-compatible PHP + imported `fifa2.sql`):**

- List / show / create for matches, players, teams, stadiums
- Edit / delete for matches and players
- Match filter view by `match_type`
- Basic Blade UI with navbar links to the main list pages

**WIP / incomplete / known gaps:**

- Sample data is a **small subset**, not a complete 2018 World Cup dataset
- Team and stadium **edit/delete** controllers and views were never finished
- Navbar search UI was removed (it previously posted to a non-existent `/action_page.php`)
- Auth scaffolding files exist under `app/Http/Controllers/Auth`, but auth routes are not wired in `routes/web.php`
- Eloquent relations are basic (e.g. string team names duplicated alongside `team_id` / `stadium_id`)
- Stack is aged (Laravel 5.5, Bootstrap 3 Sass era); no Docker / CI setup is provided here
- Not upgraded or re-verified for PHP 8+ / current Laravel
- Home-page awards/standings text is static HTML, not query-driven

## License

The Laravel skeleton portions follow Laravel’s MIT license (`composer.json`). Project-specific application code and the sample dump are provided as-is for portfolio / learning demonstration.
