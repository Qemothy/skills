# Coding Standards

For reviewers: read this file for every review, then only the topic files for the areas the diff touches.

Breaking a **MUST** is a defect. Every other rule is a default: this codebase's conventions win over it, and any other exception needs a stated reason.

## This repo

<!-- Facts an agent cannot guess, as pointers to real files: error type, tenant scoping, job queue, design tokens. -->

## Every change

- Make the smallest change that fully solves the problem. Every changed line traces to the task.
- Fix the root cause. Do not hide a defect behind a fallback, a retry, or a special case.
- Reuse what the codebase has before adding a helper, component, pattern, or dependency.
- Build for the requirement in hand, not for imagined futures.
- Never swallow an error. If ignoring one is correct, say why in a comment.
- Prefer deep modules: a lot of behaviour behind a small interface. If deleting a module would only move its complexity, not spread it across callers, inline it.
- Callers and tests go through a module's interface, never its tables or internals. Do not extract a function only to test it.
- Each behaviour change gets a test that fails without it. Cover the failure paths too.
- **MUST NOT** weaken, skip, or delete a test to get a green run.
- Back claims with evidence: "faster" needs a measurement, "works" needs a run.

## Topics

- [Security](./docs/standards/security.md): endpoints, login, permissions, tenants, user-supplied URLs, files, secrets, logs
- [API](./docs/standards/api.md): routes, input validation, request and response shapes, events
- [Data](./docs/standards/data.md): schema, migrations, queries, transactions, caching
- [Jobs and integrations](./docs/standards/jobs.md): background work, webhooks, third-party calls
- [Frontend](./docs/standards/frontend.md): UI, client state
