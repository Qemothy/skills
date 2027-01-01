---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Unless told otherwise, work on a branch named after the ticket or spec, created from the default branch. Fetch first: the local default branch may be ahead of `origin`, never behind.

Before you change behaviour, call the Skill tool with "tdd".

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review all commits made in this session. Commit any fixes on top.

## Ready-to-merge PR

The goal is a PR a human can merge. Record anything unavailable as skipped.

1. Run the full test suite and the repo's own checks (its `package.json`/build-tool scripts, its CI workflow). Fix failures.
2. Push, and open a draft PR that closes the ticket.
3. **Verify live**: exercise the changed behaviour end to end in an environment running this branch's code: preview (wait for it to deploy), else tst, else local dev. Follow the repo's testing notes. Save screenshots of visual changes outside the repo and show them only in your final response. Fix blockers once, rerun the affected checks, push, and verify once more.
4. Call the Skill tool with "pr" to write the body, keeping the closing reference and naming anything that failed or was skipped.
5. Wait for CI, and fix failures once. Mark the PR ready only if CI is green and the checks and live verification each passed or were skipped as unavailable. Otherwise leave it draft and report the blockers.
