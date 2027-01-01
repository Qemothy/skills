# Data

## Schema and migrations

- **MUST** enforce in the database every invariant it can express.
- **MUST** keep migrations compatible with the version still running: expand, migrate the data, contract in a later release.
- **MUST** read generated migrations line by line. They contain only the intended change.
- **MUST** migrate stored values, such as statuses and permission names, when renaming them.
- **MUST** store money as integer minor units or decimals, with its currency.
- For future local events, such as appointments, store the local time and IANA time zone as well as the instant.
- **MUST NOT** edit a migration that has run in a shared environment.
- Run large backfills in resumable batches, separate from the schema change. Avoid long table locks.

## Reads and writes

- **MUST** protect read-check-write sequences with an atomic statement, a lock, or a unique constraint.
- **MUST** detect stale writes where several people can edit a record, and show the conflict.
- **MUST** wrap writes that belong together in one transaction, with no network calls inside it.
- **MUST NOT** serve one user's cached data to another, including through a CDN.
- No queries inside a loop. Batch, join, or preload.
- Test queries, constraints, and migrations against the production database engine.
