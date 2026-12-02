# Both weekly restore tests fail: pgvector /dev/shm too small for a parallel HNSW build; v17 test trips on a renamed database's directory

**Date:** 2026-12-01 (failures from the 2026-11-29 Sunday runs)  
**Component:** `postgres/postgres.yaml` (pgvector StatefulSets), `postgres/backup.yaml` (`restore-test.sh`, `list-databases.sql`)  
**Severity:** High for the pgvector half: a real restore of `slashdot_news` onto the running server would have failed. The v17 half was a test defect; no backup was missing.

---

## Observed symptom

`PostgresBackupJobFailed` for both restore-test CronJobs from the 2026-11-29 runs. Every nightly dump
(`postgres-backup`, `-pgvector`, `-tracks`, `backup-volumes`, `backup-objects`) completed that night and
every night since. Both tests had passed on 11-08, 11-15 and 11-22.

pgvector (`postgres-restore-test-pgvector-29932470`), 3 of 4 databases OK:

```
pg_restore: error: could not execute query: ERROR:  could not resize shared memory segment "/PostgreSQL.3331054634" to 63999872 bytes: No space left on device
Command was: CREATE INDEX idx_story_embeddings_hnsw ON public.story_embeddings USING hnsw (embedding public.vector_cosine_ops);
[postgres-pgvector] slashdot_news: FAILED restore from slashdot_news-20261129-074001.dump
```

v17 (`postgres-restore-test-29932440`), 16 of 17 databases OK:

```
[postgres] photo_dump: FAILED, no dumps found
```

---

## Root cause

### pgvector: the server's /dev/shm was the 64M container default

The restore test replays the dump on the live `postgres-pgvector` server, so the index build runs there.
`story_embeddings` in `slashdot_news` had grown to 83 MB (21,101 rows, 2026-12-01), big enough for the
planner to give `CREATE INDEX` parallel workers (`max_parallel_maintenance_workers=2`). pgvector's parallel
HNSW build puts the graph in one dynamic shared memory segment sized from `maintenance_work_mem` (64 MB here,
minus about 3 MB: the 63,999,872 bytes in the error). With `dynamic_shared_memory_type=posix` that segment
lives in `/dev/shm`, which was a 64M tmpfs with about 4.7M already used (`df` on the pod, 2026-12-01). On
11-22 the table was still small enough to build without workers, so the same dump restored.

A disaster restore onto this server, or a `REINDEX` of that index on the live database, would have hit
the same error. The test caught a real defect.

### v17: the test walked directories, the dump walks databases

`backup.sh` dumps the databases that exist on the server; `restore-test.sh` restored the newest dump in
every directory under `/backups/<instance>/`, and failed any directory without dumps (deliberately, since
2026-10-18). On 2026-10-25 photo_dump moved to pgvector and its v17 source was renamed
`photo_dump_moved_20261025`, so dumps went to a new directory and `postgres/photo_dump/` kept only the
10-25 dump. 10-25 was a Sunday, so retention kept it for 28 days: the 11-22 test still found it, the
pruning on about 11-23 removed it, and the 11-29 test found the directory empty. The pruning removes
files but never directories. Any rename or drop would have done this 28 days later.

---

## Fix

- `postgres/postgres.yaml`: `postgres-pgvector` and `postgres-pgvector-dev` mount a memory-backed
  `emptyDir` at `/dev/shm` (`sizeLimit: 512Mi`). Pages count against the pod's 2Gi memory limit only while
  in use. The v17 instances were left at 64M: no pgvector, and at default `work_mem` their parallel
  operations need only a few MB of shared memory. Revisit if `work_mem` or `maintenance_work_mem` is raised
  there.
- `postgres/backup.yaml`: the database list is one SQL file in the scripts ConfigMap
  (`list-databases.sql`), read by both `backup.sh` and `restore-test.sh`. The restore test now tests
  every database on the server. A database on the server with no directory, no dumps, or an unreadable
  directory fails; a directory for a database that is no longer on the server is logged as `skipped`.
  An unreadable share or a failed enumeration still fails the run.

---

## Verification

- Script logic, before pushing: harness with stub `psql`/`pg_restore` over a fake share (stale empty
  directory → pass with a `skipped` line; live database with an empty or missing directory → fail;
  enumeration failure, unreadable share, empty server → fail).
- Live, 2026-12-01 (cluster-config `3483a73`): after the rollout `/dev/shm` on both pgvector pods is a 512M
  tmpfs. Manual runs from both CronJobs on that night's dumps:
  - `restore-test-pgvector-verify-1796137179`: `completed cleanly (4 databases tested)`, including
    `slashdot_news` with its HNSW index (2m17s; the run took about 30s before the table grew).
  - `restore-test-verify-1796137179`: `photo_dump: skipped, no longer on the server`, then
    `completed cleanly (17 databases tested)` (21m).
  - Both CronJobs' `lastSuccessfulTime` moved past the failed runs, and Alertmanager showed no active
    backup or restore alerts afterwards.

---

## Lessons

- A memory-backed `/dev/shm` is required configuration for any Postgres pod that builds big indexes.
  Container runtimes default it to 64M, and the failure only shows up once a table grows past the
  parallel-build threshold.
- A check that lists its targets from a different source than the producer does (directories vs
  databases) diverges silently the first time something is renamed. Both scripts now read one list.
