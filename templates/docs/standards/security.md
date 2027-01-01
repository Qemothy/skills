# Security

- **MUST** authorise on the server, denying by default and when the check itself errors.
- **MUST** check access to the specific record, and to every record ID in the request body, not only the caller's role.
- **MUST** apply the same checks on every path to the data: detail, list, search, export, bulk, download, stream, and job.
- **MUST**, where the app has tenants, scope every query, cache key, file path, and job to the tenant from the verified session, never from client input.
- **MUST NOT** let users grant access beyond their own.
- **MUST** stop server-side fetches of user-supplied URLs from reaching internal addresses, including through redirects.
- **MUST** check uploads for size and real content type, generate the stored name, and serve them so they cannot run as code.
- **MUST** rate limit login, password reset, invitation, and verification, without revealing whether an account exists.
- **MUST** keep secrets and personal data out of logs, URLs, and error messages. Refer to people by internal ID.
- **MUST** test denied access and, where the app has tenants, reads and writes across tenants.
