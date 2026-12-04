# Sample database (`fifa2.sql`)

## Purpose

`fifa2.sql` is a **phpMyAdmin SQL dump** used to recreate the MySQL/MariaDB schema and **illustrative** FIFA World Cup 2018 sample rows for this Laravel app.

It exists so a recruiter or classmate can import one file and browse CRUD screens without inventing data by hand. It is **not** an official FIFA extract and is **not** a complete tournament database.

## Provenance (from dump header)

- Tool: phpMyAdmin 4.8.4
- Host noted in dump: `127.0.0.1`
- Generation time in dump: 15 Dec 2018
- Server noted: MariaDB 10.1.37
- PHP noted: 7.0.33
- Target database name: `fifa2`

## How to import

Fresh database (recommended):

```bash
mysql -u YOUR_USER -p -e "CREATE DATABASE IF NOT EXISTS fifa2 CHARACTER SET utf8 COLLATE utf8_unicode_ci;"
mysql -u YOUR_USER -p fifa2 < fifa2.sql
```

Re-import from scratch (drops existing data):

```bash
mysql -u YOUR_USER -p -e "DROP DATABASE IF EXISTS fifa2; CREATE DATABASE fifa2 CHARACTER SET utf8 COLLATE utf8_unicode_ci;"
mysql -u YOUR_USER -p fifa2 < fifa2.sql
```

Point `.env` at that database:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=fifa2
DB_USERNAME=YOUR_USER
DB_PASSWORD=YOUR_PASSWORD
```

`php artisan db:seed` does **not** load this sample — `DatabaseSeeder` is empty on purpose. Always import `fifa2.sql`.

## Tables

| Table | Role in the app |
| --- | --- |
| `matches` | Fixtures / results CRUD (`App\Match`) |
| `players` | Player CRUD (`App\Player`) |
| `teams` | Team list / create / show (`App\Team`) |
| `stadiums` | Stadium list / create / show (`App\Stadium`) |
| `users` | Laravel default users table (empty in dump) |
| `password_resets` | Laravel default (empty) |
| `migrations` | Historical Artisan migration bookkeeping |

### Row counts in the shipped dump

- `matches`: 11
- `players`: 13
- `stadiums`: 12
- `teams`: 8
- `users`: 0

## Schema notes

- Domain tables use unsigned integer primary keys and Laravel-style `created_at` / `updated_at` columns (with older zero-date defaults on some match rows).
- Soft flags: `matches.status` and `players.status` appear in the dump / edit forms; treat as app-specific, not FIFA official fields.
- Relationships in data are partly denormalized: match rows store both stadium **name** and `stadium_id`; players store both team **name** and `team_id`.
- Charset in the dump is primarily `utf8` / `utf8_unicode_ci` (with a utf8mb4 client pragma at the top).

## Relationship to Laravel migrations

`database/migrations/` in this repo only contains:

1. `create_users_table`
2. `create_password_resets_table`

The dump’s `migrations` table also lists historical entries for matches/teams/players/stadiums migrations that are **missing from the repo**. Re-running `php artisan migrate` on a fresh DB will **not** recreate those domain tables.

**Use the SQL dump for setup.** Do not assume `migrate` + `db:seed` alone will reproduce this project.

## Limitations

- Incomplete tournament coverage (selected matches/teams/players only)
- No foreign-key constraints declared in the dump beyond primary/unique keys
- No application seeders mirror the dump
- Importing twice without dropping the database will fail on existing tables/data
