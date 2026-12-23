# feather-cdc-postgres 0.3.1 — a table keeps its shape through a re-baseline

Created: 2026-12-23
Status: IMPLEMENTED
Approved: Yes
Slice: —
Type: Fix
Review: —

## Why

On 22-Dec-2026 a lost replication slot made every run re-baseline all 122 Featherbase tables, and
warehouse models failed to build because the baseline left out `deleted_ts` (rama_dw #5261). PR #94
declares `lsn` and `deleted_ts` on a keyed baseline. Three gaps remained beside it:

1. An `append_only` table still lost both columns until its next change.
2. A source table with no rows was not created at the destination, and one emptied before a
   re-baseline was dropped.
3. A source with its own `deleted_ts` had a filled value read as a delete marker, so the row was
   removed; a source's own `lsn` was overwritten.

## Decisions

1. One function, `pg_replication.helpers.cdc_column_hints`, declares the CDC's columns for both the
   baseline and the stream. `append_only` gets `deleted_ts` without the delete behaviour.
2. An empty baseline yields dlt's `materialize_table_schema()` marker.
3. A source column that would land as `lsn` or `deleted_ts` lands as `source_lsn` /
   `source_deleted_ts`. The first version renamed the CDC's column instead; the Fable review showed
   that an application adding, dropping or renaming such a column then changed the CDC's names under
   a live table, and dlt refused every later load of the dataset. With fixed CDC names there is no
   such transition. Rows an earlier version already removed come back only with a resnapshot.
4. Readers should not name these columns at all (Siraj, 23-Dec-2026); the warehouse half is
   rama_dw PR #5262.

## Tests

`tests/test_e2e_pg.py`: shape through a lost slot, empty source tables, clashing names (also in a
spelling dlt normalises, and as part of the key), and a clashing column of another type added to a
live table, then renamed. Each failed first.
