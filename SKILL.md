---
name: body-motors-supabase
description: How to read and change Body Motors data on Supabase safely, schema discovery, read-only checks, approval before any write, backups, and how to verify a change actually landed.
---

# Body Motors: working with Supabase

Supabase project `Body Motor` (Postgres + Storage). The site reads it through `server/db.ts`. RLS is enabled on all tables.

## The one rule that matters

**Every statement that changes data or schema is pasted to the owner as text and waits for his go-ahead before it runs.** That means `INSERT`, `UPDATE`, `DELETE`, `ALTER`, `CREATE`, `DROP`, `TRUNCATE`, migrations, RLS policy changes, and anything that touches Storage.

Read-only `SELECT` is fine without asking.

When you ask, send it like this and nothing else:

```
هشغّل الـSQL ده على داتابيز بودي موتور. موافق؟

<the exact SQL>

اللي هيحصل: <row counts before → after>
```

Wait for "نفذ" / "موافق" / "go". Silence is not approval.

## Never

- `DROP`, `TRUNCATE`, or `DELETE` without a written approval **and** a backup of the affected rows first.
- Delete or "clean" rows to fix a display bug. Fix the query instead.
- Run DDL straight on production. Put the SQL in the PR description as text and let the owner run it in the Supabase SQL editor.
- Print a connection string, a service role key, or any row that holds a phone number, email or password hash in full.
- Use the service role key in browser code. It bypasses RLS.
- Mass-update `profiles.role`. Only the owner promotes admins.

## Access

Use what the machine already has: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL`. If none are present, ask the owner to add them to the machine's environment, never ask him to paste the key in chat.

```bash
psql "$DATABASE_URL" -c "select 1;"
```

If `psql` isn't installed: `apt-get install -y postgresql-client` (free).

## Discover before you assume

Table names and columns change. Always look first:

```sql
select table_name from information_schema.tables
where table_schema = 'public' order by 1;

select table_name, column_name, data_type
from information_schema.columns
where table_schema = 'public'
order by table_name, ordinal_position;

-- RLS state
select relname, relrowsecurity from pg_class
where relnamespace = 'public'::regnamespace and relkind = 'r';
```

What the schema held as of December 2026 (verify, don't trust blindly):

| Table | Holds |
|---|---|
| `brands`, `models` | the catalog, 88 brands, 578 models |
| `car_listings` | cars for sale; a new listing stays `قيد المراجعة` (pending) until an admin approves it |
| `car_requests` | buyer purchase requests from `/request-car` |
| `profiles` | users and their role (buyer / seller / broker / admin) |
| `governorates` | the 28 governorates |
| `favorites`, `partners`, `deals` | saved cars, broker partners, closed deals |
| push subscriptions | Web Push devices for admin alerts |

Storage bucket for listing photos: `car-images`.

## Read-only checks worth running

```sql
-- is there anything real in here?
select
  (select count(*) from brands)        as brands,
  (select count(*) from models)        as models,
  (select count(*) from car_listings)  as listings,
  (select count(*) from car_requests)  as requests;

-- listings by status
select status, count(*) from car_listings group by 1 order by 2 desc;

-- junk catalog values that are known to exist
select id, name from models where name ~ '^[0-9#]+$' limit 20;
```

The app caps what it reads: `getBrands` up to 400 and `getModels` up to 3000, and `brandModelMaps` is built with the same limits. If you add catalog data beyond those caps it exists in the database but never shows on the site, raise the limits in `server/db.ts` in the same PR.

## How to verify a change really landed

Do all four, in order, and paste the output in your report:

1. **Before/after in one call**, so nothing moved in between:
   ```sql
   select count(*) from car_listings where status = 'pending';
   ```
2. **Re-read the exact row** you changed:
   ```sql
   select id, status, updated_at from car_listings where id = '<id>';
   ```
3. **Read it the way the app reads it**, the same columns and filters `server/db.ts` uses, not a looser query.
4. **Open the live page** that shows it (`/cars`, `/admin`, `/request-car`) and confirm with your own eyes. A row in the database is not proof the site shows it.

## Safety net before a risky write

```sql
-- copy the rows you are about to touch
create table backup_<topic>_<yyyymmdd> as
select * from <table> where <the same filter>;

-- ...run the change...

-- prove the damage, or the fix
select count(*) from backup_<topic>_<yyyymmdd>;
```

Tell the owner the backup table's name and that it can be dropped after he checks.

## Common traps

- Supabase free tier pauses when idle. A connection error or "تعذر تحميل الإعلانات" is usually that, not a code bug. Say so instead of changing code.
- Storage objects are not deleted with their listing. Orphan images pile up in `car-images`. Don't sweep them without approval.
- Timestamps are `timestamptz`. Compare in `Africa/Cairo` when a date matters to a person.
- Duplicate-looking rows are often real (same model, different trim). Don't dedupe without approval.
