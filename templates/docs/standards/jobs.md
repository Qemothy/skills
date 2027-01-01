# Jobs and integrations

## Background jobs

- **MUST** make jobs idempotent. Each can run twice, late, or out of order.
- **MUST** keep a job invisible to workers until its transaction commits: enqueue after commit or, if the job must not be lost, write it in the same transaction through a database-backed queue or an outbox table.
- Pass IDs, not records. Load current state when the job runs, and check that the work is still needed.
- Set a timeout, a retry limit, and backoff with jitter. Do not retry permanent errors.
- Send exhausted jobs somewhere visible, with an alert and a way to replay them.
- Prevent overlapping runs of scheduled jobs, and define what happens after a missed run.
- Keep payloads readable by both the old and new version during a deploy.

## Integrations

- **MUST** set a timeout on every outbound call. A timeout means the outcome is unknown, not failed: check, or retry with the same idempotency key.
- **MUST** verify webhook signatures over the raw body, and handle duplicates. Store or enqueue the event before acknowledging it.
- Validate external responses like any other input.
- Decide what the user sees while the dependency is down.
