# Frontend

- Use the existing components and design tokens. No hard-coded colours, spacing, or one-off variants.
- Keep server data in one data-fetching layer. Derive values instead of syncing state.
- Put filters, tabs, and pagination in the URL when a user would share or reload them.
- Handle every state: loading, empty, error with a way to retry, no permission, and very long content.
- Prevent double submission, and keep the user's input after an error.
- Roll back failed optimistic updates, and ignore responses that are out of date.
- Meet WCAG 2.2 AA. Check keyboard use, and focus when dialogs open and close.
- Check the narrow screen: no horizontal page scrolling, and nothing that depends on hover.
- Where the app is translated, put no user-facing text in code.
