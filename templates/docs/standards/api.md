# API

- **MUST** validate all input on the server against an explicit schema, and accept only an allowlist of writable fields.
- **MUST** give every collection a server-enforced maximum page size and a stable sort order.
- **MUST** make payments, and any create a client may retry, safe to repeat, usually with an idempotency key.
- **MUST** give external consumers a deprecation path: add the new, keep the old working, announce a removal date, then remove.
- Shape responses explicitly. A serialised database row leaks new columns.
- Use one error shape across the API: a stable code, a safe message, and field details.
- Old and new versions overlap during a deploy and in open browser tabs. Keep the old form working until they are gone.
- Update the published API description in the same change.
