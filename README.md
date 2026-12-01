# Secure Student Lost and Found System

PHP 8+ / SQLite (PDO) / plain HTML + CSS. All seven roadmap stages are implemented: authentication and roles, student reporting with photo upload,
search and listings, claims, administrator tools, security hardening, and documentation. See `docs/SYSTEM_DOCUMENTATION.md`.

## Requirements
- PHP 8.0+ with `pdo_sqlite`, `mbstring`, `fileinfo` and `gd` (photo uploads need GD; `exif` is optional and used to keep phone photos upright). All are enabled in a default XAMPP install.
- PHP settings: `upload_max_filesize` of at least 5M and `post_max_size` of at least 8M (XAMPP's defaults are larger).
- The `sqlite3` command-line tool and `curl` are needed only to run the tests.

## First-time setup
```
php scripts/init_db.php                       # creates database/lostfound.sqlite (safe to re-run; also upgrades a Stage 1 database)
php scripts/create_user.php --role=admin --username=admin --name="System Administrator"
                                              # prompts for the password (8-72 characters)
```
To try the system with sample data instead, run `php scripts/seed_demo.php` on a fresh database (demo only; see `docs/DEMO.md`).

After that, the administrator creates student and viewer accounts in the web interface (Users > Add account).
New and reset accounts must choose their own password at first sign-in.

## Running it
**Quickest (any OS with PHP):**
```
php -S localhost:8000 -t public
```
then open http://localhost:8000

**XAMPP:** put this folder in `htdocs/lostfound`, copy `src/config.local.example.php` to `src/config.local.php`
(it sets `base_url` to `/lostfound/public`), then open http://localhost/lostfound/public/.
For a real deployment point the web server's document root at `public/` and serve it over HTTPS
(session cookies get the `Secure` flag and HSTS is sent automatically when HTTPS is detected).

## Tests
```
bash tests/run_tests.sh
```
467 automated checks across five suites (database rules, business logic, login/sessions over HTTP, full workflows and access control over HTTP, and a dry-run of the demo).
They use throw-away databases and upload folders, never `database/lostfound.sqlite`, and start their own PHP server on port 8099.

## Layout
```
public/    web root: login, items (browse/search), item (detail), photo, profile, change_password, admin|student|viewer folders, assets
src/       config, db, helpers, users, auth, items, uploads, claims, layout
database/  schema.sql (+ lostfound.sqlite once created)
storage/   uploaded photos (outside the web root; served only through photo.php)
scripts/   init_db.php, create_user.php, seed_demo.php (CLI only)
tests/     run_tests.sh and the four suites, fixtures
docs/      SYSTEM_DOCUMENTATION.md, DEMO.md (step-by-step demonstration script), screenshots/ (13 screenshots of the system)
```

## Backups
Copy `database/lostfound.sqlite` and `storage/uploads/` together.

## Credits
The Cavite State University logo comes from the project proposal document and appears on the sign-in page, the header, the browser tab icon and printed reports (`public/assets/img/`). Confirm with the university that this use is allowed for your submission.
