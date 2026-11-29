# PostgreSQL for Cinema

The current schema consists of [baseline 0001](../backend/migrations/0001_baseline.sql) plus [migration 0003](../backend/migrations/0003_booking_integrity.sql), [migration 0004](../backend/migrations/0004_finite_money.sql), [migration 0005](../backend/migrations/0005_username_case_insensitive.sql) and [migration 0006](../backend/migrations/0006_username_validation.sql). Migration 0002 grants permissions to the runtime role if that role is used. The [demo seed](../backend/seeds/demo.sql) and the [permissions for a new Compose volume](../backend/migrations/compose-role.sql) have their own lifecycles. PostgreSQL needs the `btree_gist` extension. Migrations were verified on PostgreSQL 18.

| Folder | Content |
|---|---|
| `cloud/` | Scripts that load the schema, runtime role and demo seed into the Neon cloud database |
| `demo/` | SQL scripts used in the live demo |
| `dump/` | Schema and full demo dump (schema 0006) |
| `model/` | Physical and logical ERD (Draw.io, PDF, PNG) |
| `maintenance/` | One-off maintenance script for confirmed test accounts |
| `verification/0006/` | Verification results for migration 0006 |

## Neon Cloud Database

The submitted configuration keeps the database on Neon (PostgreSQL 18, Singapore) while the API and frontend run on the demo PC. See [Use the Neon Cloud Database](../README.md#use-the-neon-cloud-database). `cloud/apply_neon.ps1` applies 0001 to 0006, creates the `cinema_api` runtime role from `cloud/setup_neon.sql`, and loads the seed. With `-Demo` it runs `demo/main.sql`, `demo/exceptions.sql` and `demo/permissions_grants.sql` against Neon. The demo scripts only accept databases whose names start with `cinema_test_`.

## Create a New Database

To run with Compose, follow the [root README](../README.md). To manage the server yourself, use a setup role that can create databases and extensions. The example below creates a new database named `cinema_demo` and runs from the repository root with the PostgreSQL client:

```sh
createdb cinema_demo
psql -X -v ON_ERROR_STOP=1 -d cinema_demo -f backend/migrations/0001_baseline.sql
psql -X -v ON_ERROR_STOP=1 -d cinema_demo -f backend/migrations/0003_booking_integrity.sql
psql -X -v ON_ERROR_STOP=1 -d cinema_demo -f backend/migrations/0004_finite_money.sql
psql -X -v ON_ERROR_STOP=1 -d cinema_demo -f backend/migrations/0005_username_case_insensitive.sql
psql -X -v ON_ERROR_STOP=1 -d cinema_demo -f backend/migrations/0006_username_validation.sql
psql -X -v ON_ERROR_STOP=1 -d cinema_demo -f backend/seeds/demo.sql
```

Set `PGHOST`, `PGPORT`, `PGUSER` and the libpq credentials for the setup session. The API uses a separate runtime role. See the list of permissions in the [database contract](../docs/database/postgresql_flask_integration_contract.md). The password tool can be run again with `python backend/scripts/set_demo_passwords.py --username admin` using its own `SETUP_DB_*` variables.

## Database With Existing Data

Upgrade an existing database only after approval. **Note for Docker Compose:** `docker compose restart` or `docker compose up` **does not run the init scripts again** in `/docker-entrypoint-initdb.d/` when the `cinema_data` volume already exists. New migrations must be applied manually with the database owner role (`cinema_owner`).

1. **Stop every writer** to the project (for example `docker compose stop api`), then check the current catalog and any abnormal data before taking a backup.
2. **Create a custom-format backup and a globals dump without passwords**, and test the restore on an isolated cluster or database before touching the primary:

```sh
# Example with Compose (run from the root directory)
docker compose exec -T db pg_dump -Fc -U cinema_owner -d cinema > cinema_pre_upgrade.dump
docker compose exec -T db pg_dumpall --globals-only --no-role-passwords -U cinema_owner > cinema_globals.sql
```

3. On the restored copy, run `python -m scripts.check_schema` from `backend/` (a `readonly=True` session). It checks tables, functions, enabled triggers, indexes, constraints (including `0003`, `0004`, the `users_username_lower_key` index from `0005` and the username CHECK from `0006`), the type `bookings.total_amount numeric(12,2)`, `booking_seats.showtime_id NOT NULL`, the `btree_gist` extension and the column `movies.poster_url`.
4. Compare definitions with `pg_dump --schema-only --no-owner --no-privileges` between the copy and a new database built from the same migration chain on the same major version. Also **compare the runtime role grants separately**, the **constraints (`convalidated = true`)** and the **fingerprint and row counts** of the seven tables before and after the upgrade:

```sql
-- Check grants of cinema_api
SELECT table_name, privilege_type
FROM information_schema.role_table_grants
WHERE grantee = 'cinema_api' AND table_schema = 'public'
ORDER BY table_name, privilege_type;

-- Check that the 0003 and 0004 constraints are validated
SELECT conname, contype, convalidated
FROM pg_constraint
WHERE connamespace = 'public'::regnamespace
  AND conname IN (
    'bookings_id_showtime_key',
    'booking_seats_booking_showtime_fkey',
    'booking_seats_showtime_seat_key',
    'showtimes_ticket_price_finite',
    'bookings_total_amount_finite',
    'booking_seats_price_at_booking_finite'
  )
ORDER BY conname;

-- Quick fingerprint by row count and historical totals
SELECT 'users' AS tbl, count(*) AS cnt, NULL::numeric AS total_sum FROM users
UNION ALL SELECT 'movies', count(*), NULL FROM movies
UNION ALL SELECT 'theater_rooms', count(*), NULL FROM theater_rooms
UNION ALL SELECT 'seats', count(*), NULL FROM seats
UNION ALL SELECT 'showtimes', count(*), NULL FROM showtimes
UNION ALL SELECT 'bookings', count(*), COALESCE(sum(total_amount), 0) FROM bookings
UNION ALL SELECT 'booking_seats', count(*), COALESCE(sum(price_at_booking), 0) FROM booking_seats;
```

5. **Choose the migrations to apply as the owner (`cinema_owner`):**
   - If the database is at `0002` (no `0003` yet): apply `0003_booking_integrity.sql`, `0004_finite_money.sql`, then `0005_username_case_insensitive.sql`.
   - If the database is already at `0003`: apply `0004_finite_money.sql`, then `0005_username_case_insensitive.sql`.
   - If the database is already at `0004`: apply `0005_username_case_insensitive.sql`.
   - When the copy is already at 0005, continue with the [0006 procedure](#unified-username-policy-0006).
   - Never run `0001_baseline.sql` or `backend/seeds/demo.sql` again on existing data.

## Movie Delete Permission on an Existing Database

A new Compose database applies the [movie delete permission migration](../backend/migrations/0002_movie_delete_permissions.sql) automatically. For an existing Compose volume, run the following from the root to update the permissions of the `cinema_api` role with the database owner account:

```powershell
Get-Content -Raw backend/migrations/0002_movie_delete_permissions.sql |
  docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U cinema_owner -d cinema
```

For a self-managed PostgreSQL server, the database owner grants `DELETE` on `movies` and `showtimes` to the role that runs Flask. The grant statement can be run again safely.

## Booking Integrity Upgrade (0003)

Back up first, then test the restore and the upgrade on a copy. Schedule a maintenance window, because the migration locks the booking and booking detail tables, backfills data and builds a unique index. Stop the writers to the target database while it runs. For an existing Compose volume that has not applied 0003 yet, run this once from the root with the owner role:

```sh
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U cinema_owner -d cinema < backend/migrations/0003_booking_integrity.sql
```

In PowerShell, put `Get-Content -Raw backend/migrations/0003_booking_integrity.sql |` before the `docker compose exec` command instead of the `<` redirect. For a self-managed PostgreSQL server, use `psql -X -v ON_ERROR_STOP=1 -d <database> -f backend/migrations/0003_booking_integrity.sql`. Do not run 0001 or the seed again on existing data.

If error 23505 appears because of seats that were held twice before, the migration stops and rolls back. The data owner must reconcile the affected bookings before applying it again. If the lock cannot be obtained within 5 seconds, check for active writers and retry in the maintenance window. After it runs, verify precision 12 and scale 2 and the two constraints `booking_seats_showtime_seat_key` and `booking_seats_booking_showtime_fkey`. Do not lower the precision to 10,2 once totals beyond the old range exist.

## Finite Money Domain Upgrade (0004)

When 0003 has been applied, continue in the same maintenance window, after stopping the writers and verifying the backup through an isolated restore:

```sh
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U cinema_owner -d cinema < backend/migrations/0004_finite_money.sql
```

In PowerShell, use `Get-Content -Raw backend/migrations/0004_finite_money.sql |` followed by the same `docker compose exec` command. For a self-managed PostgreSQL server, use `psql -X -v ON_ERROR_STOP=1 -d <database> -f backend/migrations/0004_finite_money.sql`. The file checks the data under lock and stops with 23514, reporting the row count per table if it finds NaN, Infinity or -Infinity. It never repairs data on its own. If 0003 has just been committed and 0004 stops, the database stays at 0003.

Before reopening the writers, confirm that the three constraints `showtimes_ticket_price_finite`, `bookings_total_amount_finite` and `booking_seats_price_at_booking_finite` all have `convalidated = true`. Compare booking and seat history with the state before the migration, call `/health` and `/health/db`, then run a smoke test of catalog, booking, payment and cancellation on an allowed showtime. If recovery is needed after the commit, stop the writers and restore on another cluster before switching to an approved connection. Do not reset the volume or lower the precision.

## Case-Insensitive Usernames (0005)

In version 0005 the API stores usernames in NFKC form with leading and trailing whitespace removed, and compares them without regard to case (`Customer1`, ` customer1 ` and the full-width `ｃｕｓｔｏｍｅｒ１` are the same account as `customer1`). `0005_username_case_insensitive.sql` adds the unique index `users_username_lower_key` on `lower(username)`. The file checks the data under lock and stops without changing it: `23505` if two names differ only in case, and `23514` if a name still has surrounding whitespace or is not in NFKC form (that name could not be typed again at login). The reconciliation query is in the HINT of the error.

```sh
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U cinema_owner -d cinema < backend/migrations/0005_username_case_insensitive.sql
```

## Independent Verification

From the root, run `docker compose --profile test run --build --rm verify`. If a separate test server already exists, use `python backend/tests/run_database.py`. The old Bash command `bash database/tests/run_all.sh` still calls the same runner. An explicit test port or `PGPORT` must be set when using this wrapper. Both the integrity and the reconciliation checks run with `psql`, and the concurrency checks commit to the runner's own database. [Test documentation](../docs/database/database_test_documentation.md)

## Unified Username Policy (0006)

On a restored copy at schema 0005, migration 0006 keeps the unique index `users_username_lower_key`, applies one CHECK to every account and stops with SQLSTATE `23514` if any invalid row remains. The column type is `varchar` and the CHECK enforces the 60-character limit. This keeps trailing whitespace in the original input so that the CHECK can detect it when data is written with direct SQL. React, the legacy UI and Flask all check both the original input and the NFKC-normalized result. The frontend sends the original input so Flask can check it again and store the normalized value. PostgreSQL requires the normalized value on INSERT and UPDATE. Login keeps accepting surrounding whitespace through the existing lookup.

1. With approval, stop the writers, back up the 0005 database and check the restore on a separate target. Keep the old database and volume. Confirm that the two approved test accounts still have the correct ID, username and role, have no bookings and have no new dependencies. In another environment, skip the deletion step unless the two rows are confirmed test data.
2. On the verified target copy, run `psql -X -v ON_ERROR_STOP=1 -d <target-database> -f database/maintenance/remove_confirmed_test_accounts.sql`. The script locks two tables, verifies identity and dependencies, and commits only if exactly two rows are deleted. This is a separate maintenance operation.
3. Run `psql -X -v ON_ERROR_STOP=1 -d <target-database> -f backend/migrations/0006_username_validation.sql`. If violating data remains, keep the website at 0005 and decide each row before trying again. The lock wait for each step is 5 seconds.
4. Verify that `users_username_format_check` is validated, that the 0005 unique index is still in force, and that only the two approved rows have disappeared. Compare the checksum of the remaining accounts, the booking history and the sequences. Run `python -m scripts.check_schema` from the `backend/` directory and smoke test with an image set of the same version before reopening writes.
5. If any check fails before writes are reopened, restart the 0005 services with the old volume. If writes were already reopened, stop the writers and reconcile the new transactions before switching the connection.

Compose applies the 0006 file automatically on a new volume. For an existing volume, follow the upgrade procedure above. The demo dump and the current ERD are for schema 0006.
