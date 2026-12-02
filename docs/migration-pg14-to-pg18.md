# Migrating Torq's database from PostgreSQL 14 to PostgreSQL 18

This guide covers migrating a Torq production database from `docker.io/timescale/timescaledb:latest-pg14` to `docker.io/timescale/timescaledb:latest-pg18`. It was validated on a real production migration with the following source and target versions:

| Component | Source | Target |
|---|---|---|
| PostgreSQL | 14.9 | 18.6 |
| TimescaleDB | 2.12.2 | 2.29.2 |
| Container image | `docker.io/timescale/timescaledb:latest-pg14` | `docker.io/timescale/timescaledb:latest-pg18` |
| PGDATA path in container | `/var/lib/postgresql/data` | `/var/lib/postgresql/18/docker` |

The migration relies on a logical dump (`pg_dump -Fc`) followed by a restore into a fresh pg18 volume. In-place binary upgrades (`pg_upgrade`) are not covered — Timescale extension interactions make them fragile across four major PG versions and this many extension bumps.

The `_pg14` and `_pg18` suffixes throughout are just names; substitute whatever your existing container/volume are called.

## What this guide covers

- Bringing the Timescale extension up on pg14 first (2.12 → 2.19+) to reduce the cross-version catalog jump.
- Taking a `pg_dump` and moving it via `podman cp` (avoids a podman stdout-cleanup race).
- Restoring into pg18 with a filtered TOC that skips Timescale's internal catalog data (2.19 and 2.29 have different `_timescaledb_catalog` / `_timescaledb_config` schemas).
- Fixing PG18's stricter default `search_path` behavior for PL/pgSQL functions with unqualified references.
- Deduplicating chunks in the `forward` hypertable where the restore double-inserted data (per-chunk `ctid`, never cross-chunk).
- Verifying and starting Torq back up.

Expected downtime: 45–90 minutes for a ~15 GB DB. Bulk of the time is the actual `pg_dump` + `pg_restore`.

## Prerequisites

- Enough free disk for the migration: roughly 2× your DB size on-disk plus the dump file (~1× DB size after `pg_dump -Fc`).
- Podman (or Docker — commands work with `docker` substituted).
- Torq stopped throughout the migration. It's not safe to write to either the pg14 or pg18 container during the dump/restore.

Set once so the commands below are copy-pasteable:

```sh
DB_PASSWORD='<your-postgres-password>'
CONTAINER_PG14=torqdb                # your existing pg14 container
CONTAINER_PG18=torq_db_pg18          # new container name
VOLUME_PG14=torq_db                  # your existing pg14 volume
VOLUME_PG18=torq_db_pg18             # new pg18 volume name
DB=torq                              # database name
```

## Phase 0 — Sanity check the source

Confirm what you're on before touching anything.

```sh
podman inspect "$CONTAINER_PG14" --format '{{range .Mounts}}{{.Name}} -> {{.Destination}}{{"\n"}}{{end}}'
podman exec "$CONTAINER_PG14" psql -U postgres -c "SELECT version();"
podman exec "$CONTAINER_PG14" psql -U postgres -c \
  "SELECT extname, extversion FROM pg_extension WHERE extname='timescaledb';"

# Row counts on the big tables — save these numbers to compare against pg18 later.
podman exec "$CONTAINER_PG14" psql -U postgres -d "$DB" -c "
  SELECT relname, n_live_tup
  FROM pg_stat_user_tables
  WHERE relname IN ('payment','forward','htlc_event','channel_event','node_event')
  ORDER BY relname;"
```

Stop Torq so nothing writes during the dump:

```sh
podman stop torq
```

## Phase 1 — Bring Timescale up-to-date on PG14

TimescaleDB 2.12 → 2.29 changes several internal catalog schemas (`_timescaledb_catalog.chunk`, `_timescaledb_config.bgw_job`, etc.). Restoring across that many minor versions in one step is fragile. Bump the extension on the source first so the dump comes out at a much closer-to-target Timescale version.

```sh
# Pull the latest pg14 image (currently ships with Timescale 2.19+).
podman pull docker.io/timescale/timescaledb:latest-pg14

# Swap the container binary; keep the volume.
podman stop "$CONTAINER_PG14"
podman rm "$CONTAINER_PG14"
podman run -d --name "$CONTAINER_PG14" --network=host \
  -v "$VOLUME_PG14":/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD="$DB_PASSWORD" \
  docker.io/timescale/timescaledb:latest-pg14

# Wait for readiness.
until podman exec "$CONTAINER_PG14" pg_isready -U postgres >/dev/null 2>&1; do sleep 1; done

# Walk the extension through its version-by-version migrations.
podman exec "$CONTAINER_PG14" psql -U postgres -d "$DB" -c \
  "ALTER EXTENSION timescaledb UPDATE;"

# Verify — should show something around 2.19+.
podman exec "$CONTAINER_PG14" psql -U postgres -d "$DB" -c \
  "SELECT extversion FROM pg_extension WHERE extname='timescaledb';"
```

## Phase 2 — Dump

`pg_dump` piped to a host file has occasionally raced with podman's exec cleanup. Write inside the container, then copy out:

```sh
podman exec "$CONTAINER_PG14" pg_dump -U postgres -Fc -d "$DB" -f /tmp/torq_backup.dump
podman cp "$CONTAINER_PG14":/tmp/torq_backup.dump ./torq_backup.dump
podman exec "$CONTAINER_PG14" rm /tmp/torq_backup.dump

# Verify.
ls -lh torq_backup.dump
pg_restore --list torq_backup.dump | wc -l                            # thousands of entries
pg_restore --list torq_backup.dump | grep -c "_hyper_.*_chunk"        # hundreds+
```

### Expected warnings during pg_dump

These are informational — they don't indicate data loss:

```
pg_dump: warning: there are circular foreign-key constraints on this table: chunk / hypertable / continuous_agg
pg_dump: NOTICE:  hypertable data are in the chunks, no data will be copied
```

The `pre_restore` / `post_restore` helpers handle both.

## Phase 3 — Start PG18

Keep the pg14 container as a fallback by renaming it, then start pg18 on a fresh volume. The pg18 image's default `PGDATA` is `/var/lib/postgresql/18/docker`, so mount one level above at `/var/lib/postgresql/18`.

> **Note:** this guide mounts the new volume at `/var/lib/postgresql/18`. The Podman example in the Torq README mounts it at `/var/lib/postgresql`, the path the pg18 image declares as its volume. Either way PGDATA (`/var/lib/postgresql/18/docker`) is inside the volume. Pick one layout per volume and don't mix them.

```sh
podman stop "$CONTAINER_PG14"
podman rename "$CONTAINER_PG14" torqdb_pg14   # keep for rollback
# Do NOT delete the pg14 volume yet.

podman pull docker.io/timescale/timescaledb:latest-pg18
podman run -d --name "$CONTAINER_PG18" --network=host \
  -v "$VOLUME_PG18":/var/lib/postgresql/18 \
  -e POSTGRES_PASSWORD="$DB_PASSWORD" \
  docker.io/timescale/timescaledb:latest-pg18

until podman exec "$CONTAINER_PG18" pg_isready -U postgres >/dev/null 2>&1; do sleep 1; done

# Confirm we're on pg18 + Timescale 2.29+.
podman exec "$CONTAINER_PG18" psql -U postgres -c \
  "SELECT current_setting('server_version'), extversion FROM pg_extension WHERE extname='timescaledb';"
```

## Phase 4 — Prepare the target database

Create the target, pin `search_path` at the DB level, and enable the Timescale extension:

```sh
podman exec "$CONTAINER_PG18" createdb -U postgres "$DB"

# PG18 tightened default search_path behavior for restore sessions. Pin
# public here so ordinary sessions still resolve unqualified references.
# (Not enough on its own — see Phase 5's ALTER FUNCTION for the sharper fix.)
podman exec "$CONTAINER_PG18" psql -U postgres -c \
  "ALTER DATABASE $DB SET search_path = public, \"\$user\";"

podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -c \
  "CREATE EXTENSION IF NOT EXISTS timescaledb;"

# Copy the dump into the container.
podman cp ./torq_backup.dump "$CONTAINER_PG18":/tmp/torq_backup.dump
```

### Filter the TOC to skip Timescale's internal catalog schemas

Even after Phase 1's extension update on pg14, some `_timescaledb_catalog` and `_timescaledb_config` catalog rows won't restore cleanly into 2.29's catalog schema. Timescale rebuilds those from `CREATE HYPERTABLE` calls anyway — skip them.

```sh
podman exec "$CONTAINER_PG18" pg_restore -l /tmp/torq_backup.dump \
  > /tmp/toc.list
grep -v -E "_timescaledb_(catalog|config)" /tmp/toc.list > /tmp/toc_filtered.list
podman cp /tmp/toc_filtered.list "$CONTAINER_PG18":/tmp/toc_filtered.list

# Sanity: user data (chunk COPYs) still present.
grep -c "TABLE DATA _timescaledb_internal._hyper" /tmp/toc_filtered.list
# Should print a large number (hundreds+).
```

## Phase 5 — Restore in explicit sections

Restoring pre-data + data + post-data as three separate `pg_restore` invocations lets us intervene between phases to fix the search_path issue.

```sh
# Restore mode: disables Timescale background workers and integrity checks.
podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -c \
  "SELECT timescaledb_pre_restore();"

# Pre-data (schemas, tables, functions).
podman exec "$CONTAINER_PG18" pg_restore --section=pre-data \
  --use-list=/tmp/toc_filtered.list --exit-on-error --no-owner \
  -U postgres -d "$DB" /tmp/torq_backup.dump
```

### Pin `search_path` on Torq's PL/pgSQL functions

`pg_restore` emits `SELECT pg_catalog.set_config('search_path', '', false)` at the top of every restore script. Torq's PL/pgSQL functions rely on session `search_path` to resolve unqualified references (e.g. `SELECT * FROM api_handle_group`). With `search_path = ''` those lookups fail during the data COPY (a CHECK constraint fires the function, which then can't find its dependent table).

Fix: pin `search_path = public` on each affected function. The single-line ALTER below is the minimum required to unblock the known offender. The batch DO block covers the rest — do both.

```sh
# Known offender.
podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -c \
  "ALTER FUNCTION public.exists_api_handle_in_api_handle_group(text) SET search_path = public;"

# Batch pin every user function under public that doesn't already have a
# search_path set. Wrapped in EXCEPTION handling so one failure doesn't
# halt the loop.
podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" <<'SQL'
DO $$
DECLARE r RECORD;
BEGIN
    FOR r IN
        SELECT n.nspname AS schema_name, p.proname,
               pg_get_function_identity_arguments(p.oid) AS args
        FROM pg_proc p
        JOIN pg_namespace n ON n.oid = p.pronamespace
        WHERE n.nspname = 'public'
          AND (p.proconfig IS NULL OR NOT (p.proconfig::text LIKE '%search_path=%'))
    LOOP
        BEGIN
            EXECUTE format('ALTER FUNCTION %I.%I(%s) SET search_path = public',
                           r.schema_name, r.proname, r.args);
        EXCEPTION WHEN OTHERS THEN
            RAISE NOTICE 'skipped %.%(%): %',
                r.schema_name, r.proname, r.args, SQLERRM;
        END;
    END LOOP;
END $$;
SQL
```

### Data

```sh
podman exec "$CONTAINER_PG18" pg_restore --section=data \
  --use-list=/tmp/toc_filtered.list --exit-on-error --no-owner \
  -U postgres -d "$DB" /tmp/torq_backup.dump
```

For a 15 GB dump on typical hardware, this takes 20–45 minutes. `--exit-on-error` bails immediately if a COPY fails, so silence = success.

## Phase 6 — Deduplicate the `forward` hypertable

On the source (2.19) `pg_dump` correctly emits the parent `forward` COPY as empty (data lives in chunks). On the target (2.29) during `timescaledb_pre_restore` mode, the parent COPY is no longer a no-op — it routes rows to chunks. Chunks also get their own direct COPYs from the dump. Result: every row in `forward` is inserted twice.

Diagnose:

```sh
# Expect ~2× the pg14 count if doubled.
podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -c "SELECT count(*) FROM forward;"

# Dup groups.
podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -c "
  SELECT count(*) AS duplicate_groups, sum(cnt - 1) AS rows_to_delete
  FROM (
      SELECT node_id, time, time_ns, COUNT(*) AS cnt
      FROM forward
      GROUP BY node_id, time, time_ns
      HAVING COUNT(*) > 1
  ) x;"
```

If `duplicate_groups` is roughly the pg14 count and `rows_to_delete` matches, deduplicate:

```sh
# CRITICAL: dedupe PER CHUNK. ctid is unique within a chunk, not across
# chunks — a cross-chunk WHERE ctid IN (...) will delete far too much.
podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" <<'SQL'
DO $$
DECLARE r RECORD;
BEGIN
    FOR r IN
        SELECT format('%I.%I', chunk_schema, chunk_name) AS full_name
        FROM timescaledb_information.chunks
        WHERE hypertable_name = 'forward'
    LOOP
        EXECUTE format($q$
            WITH ranked AS (
                SELECT ctid,
                       ROW_NUMBER() OVER
                         (PARTITION BY node_id, time, time_ns ORDER BY ctid) AS rn
                FROM %s
            )
            DELETE FROM %s WHERE ctid IN (SELECT ctid FROM ranked WHERE rn > 1)
        $q$, r.full_name, r.full_name);
    END LOOP;
END $$;
SQL
```

Verify:

```sh
podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -c "SELECT count(*) FROM forward;"
# Should be within a small % of the pg14 count (a small delta is expected —
# compressed chunks on the source aren't always fully hydrated by pg_dump).
```

### Check the other hypertables

`payment`, `htlc_event`, `channel_event`, `node_event`, etc. usually don't get the same doubling — but confirm before running post-data:

```sh
for tbl in payment forward htlc_event channel_event node_event; do
  echo "=== $tbl ==="
  echo -n "pg14: "
  podman exec torqdb_pg14 psql -U postgres -d "$DB" -tA -c "SELECT count(*) FROM $tbl;"
  echo -n "pg18: "
  podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -tA -c "SELECT count(*) FROM $tbl;"
done
```

For each table where pg18 ≈ 2 × pg14, run the same per-chunk DO block above, substituting the table name and the appropriate `PARTITION BY` columns (check `\d <table>` for the natural key). Small percentage deltas (<1%) are usually compressed-chunk-related and safe to accept.

## Phase 7 — Post-data and finalize

```sh
podman exec "$CONTAINER_PG18" pg_restore --section=post-data \
  --use-list=/tmp/toc_filtered.list --exit-on-error --no-owner \
  -U postgres -d "$DB" /tmp/torq_backup.dump

podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -c \
  "SELECT timescaledb_post_restore();"

podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -c "ANALYZE;"
```

If post-data errors on a unique constraint addition, another hypertable has duplicates we missed. The error names the exact chunk-level constraint (e.g. `1000_5887_unique_time_ns` → chunk 1000 of hypertable 3). Rerun the per-chunk dedupe on that hypertable, then retry post-data.

### Sanity checks

```sh
# Hypertables all present.
podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -c \
  "SELECT hypertable_name FROM timescaledb_information.hypertables ORDER BY hypertable_name;"

# Row counts vs pg14 (final).
podman start torqdb_pg14 2>/dev/null || true
until podman exec torqdb_pg14 pg_isready -U postgres >/dev/null 2>&1; do sleep 1; done
for tbl in payment forward htlc_event channel_event node_event; do
  echo "=== $tbl ==="
  echo -n "pg14: "
  podman exec torqdb_pg14 psql -U postgres -d "$DB" -tA -c "SELECT count(*) FROM $tbl;"
  echo -n "pg18: "
  podman exec "$CONTAINER_PG18" psql -U postgres -d "$DB" -tA -c "SELECT count(*) FROM $tbl;"
done
podman stop torqdb_pg14
```

Any hypertable where pg18 ≪ pg14 (more than a few % missing) points at chunks that didn't restore — usually because they were compressed on the source. If the delta is unacceptable, decompress the source and redump:

```sh
# On the pg14 container only (with Timescale 2.19+ per Phase 1):
podman exec "$CONTAINER_PG14" psql -U postgres -d "$DB" -c "
  SELECT decompress_chunk(format('%I.%I', chunk_schema, chunk_name)::regclass)
  FROM timescaledb_information.chunks
  WHERE is_compressed = true;"
```

Then redump and restart from Phase 2.

## Phase 8 — Start Torq

Start Torq against the migrated pg18:

```sh
podman start torq
podman logs -f torq
```

Watch for connection errors. Torq will run any pending migrations (including the version-check migration if you deploy the branch that adds it — that check will pass on pg18 + Timescale 2.x). Give it a few minutes for the poll cycles to settle, then compare a few dashboards to a snapshot taken before the upgrade.

## Rollback

At any point before Phase 9 cleanup, revert to pg14:

```sh
podman stop torq
podman stop "$CONTAINER_PG18"
podman rename "$CONTAINER_PG18" torqdb_pg18_broken
podman rename torqdb_pg14 "$CONTAINER_PG14"
podman start "$CONTAINER_PG14"
podman start torq
```

The pg14 volume and dump file are untouched — recovery is seconds.

## Phase 9 — Cleanup (after verification window)

Once Torq has run stably on pg18 for a day or two:

```sh
podman rm torqdb_pg14
podman volume rm "$VOLUME_PG14"
rm ./torq_backup.dump
```

## Recap of the gotchas we hit

- **PG18 changed the image's default `PGDATA`** from `/var/lib/postgresql/data` to `/var/lib/postgresql/18/docker`. Volume mount at `/var/lib/postgresql/18` puts PGDATA inside the volume.
- **Podman stdout streaming raced on cleanup** during `pg_dump` — write inside the container then `podman cp`.
- **Timescale 2.19 → 2.29 catalog schema changes** cause direct `_timescaledb_catalog` / `_timescaledb_config` restore to fail. Filter them out of the TOC; Timescale rebuilds them.
- **PG18's stricter default `search_path`** breaks Torq's PL/pgSQL functions with unqualified references. Batch `ALTER FUNCTION ... SET search_path = public` before the data COPY runs.
- **`forward` hypertable double-inserts** on 2.29's target because the parent COPY is no longer a no-op during `pre_restore`. Per-chunk dedupe fixes it.
- **`ctid` is unique per chunk, not across chunks.** Any dedupe that uses `WHERE ctid IN (...)` at the hypertable level will delete rows across unrelated chunks. Always iterate chunks.
- **Compressed chunks on the source** aren't always fully hydrated by `pg_dump`. Small row-count losses (<1%) are the usual symptom. Decompress on source and redump if data completeness matters.
