# Secure Student Lost and Found System

PHP 8+ / SQLite (PDO) / plain HTML + CSS. **Current status: Stage 1 (foundation) only** - login, logout, roles, dashboards, database schema.

## Requirements
- PHP 8.0 or newer with the `pdo_sqlite` and `mbstring` extensions (both are enabled in a default XAMPP install).
- The `sqlite3` command-line tool and `curl` are only needed to run the HTTP tests.

## First-time setup
```
php scripts/init_db.php                       # creates database/lostfound.sqlite (safe to re-run)
php scripts/create_user.php --role=admin --username=admin --name="System Administrator"
                                              # prompts for the password (min 8 characters)
```
Test accounts for the other roles can be created the same way (`--role=student --username=2021-0001 --student-number=2021-0001 ...`, `--role=viewer ...`).
Until the administrator account-management screen exists (Stage 5), this script is how accounts are created.

## Running it
**Quickest (any OS with PHP):**
```
php -S localhost:8000 -t public
```
then open http://localhost:8000

**XAMPP:** put this folder in `htdocs/lostfound`, copy `src/config.local.example.php` to `src/config.local.php`
(it sets `base_url` to `/lostfound/public`), then open http://localhost/lostfound/public/.
For a real deployment, point the web server's document root at `public/` so nothing else is reachable.
Each non-public folder also has a `.htaccess` that denies direct access as a second layer (Apache only).

## Tests
```
bash tests/run_tests.sh
```
Uses throw-away databases (never touches `database/lostfound.sqlite`) and starts its own PHP server on port 8099.

## Layout
```
public/    web root: login.php, logout.php, index.php, admin|student|viewer/dashboard.php, assets/style.css
src/       config, db (PDO), helpers (CSRF, logging), users, auth (sessions, roles), layout
database/  schema.sql (+ lostfound.sqlite once created)
scripts/   init_db.php, create_user.php (CLI only)
tests/     test_database.php, test_http.sh, run_tests.sh
```

## Security notes (Stage 1)
- Passwords: `password_hash()` / `password_verify()`; unknown-user logins verify against a dummy hash to keep timing similar.
- Sessions: HttpOnly + SameSite=Lax cookie, strict mode, new session id at login, idle timeout (default 30 min), destroyed on logout.
- Role and active status are re-read from the database on every request (deactivation/role changes apply immediately).
- All SQL uses PDO prepared statements; all output is HTML-escaped; logout and login are CSRF-protected.
- Activity log table is append-only (database triggers block UPDATE/DELETE).
- Timestamps are stored in UTC.
