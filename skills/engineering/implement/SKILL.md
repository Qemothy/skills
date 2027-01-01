---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

1. **Branch.** Unless told otherwise, create a branch named after the ticket or spec from the default branch. Fetch first: the local default branch may be ahead of `origin`, never behind.
2. **Build.** Read the repo's coding standards, plus any topic files they link to for the areas this work touches. Before you change behaviour, call the Skill tool with "tdd". Run typechecking and single test files regularly. Commit.
3. **Review.** Call the Skill tool with "code-review" once, on all commits made in this session. Commit any fixes on top.
4. **Check.** Run every pre-push check the repo documents, including the full test suite; if none are documented, take them from package scripts and CI config. Fix failures. If the repo has no static checks or no tests, record them as skipped.
5. **Open a draft PR** that closes the ticket.
6. **Verify live.** Exercise the new or changed behaviour, UI or backend, end to end in an environment running this branch's code: preview (wait for it to deploy), else tst, else local dev. Fix blockers once, rerun the affected checks, push, and verify once more. If no environment or tool is available, record it as skipped. Save screenshots of visual changes to a temporary directory outside the repo and show them only in your final response.
7. **Finish.** Call the Skill tool with "pr" to write the body, keeping the closing reference and naming anything that failed or was skipped. Wait for any CI on the PR to finish, and fix failures once. Mark the PR ready only if CI is green and the checks and live verification each passed or were skipped as unavailable. Otherwise leave it draft and report the blockers. A human merges.
