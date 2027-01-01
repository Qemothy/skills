---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, pushed as a **ready-to-merge PR** to the repo default branch, with every ticket resolved the way the issue tracker closes work. Stop before merging; a human makes the merge decision.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph. Locate the repo's coding standards, documented pre-push checks and environment notes, and pass their paths to the subagents that need them.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch, named after the spec, from the default branch unless told otherwise. Fetch first: the local default branch may be ahead of `origin`, never behind.

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - reads the coding standards, plus any topic files they link to for the areas its ticket touches, then calls the Skill tool with `tdd` to build the ticket;
   - runs the fast checks: its own tests, linters, and formatters;
   - merges the integration branch tip into its own branch before reporting done.

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, call the Skill tool with `code-review` once on the integration branch. Fix all issues raised by the code review in a single fresh **implementer subagent**.

8. Use a **validation subagent** to run every documented pre-push check on the integration branch, including the full test suite; if none are documented, it takes them from package scripts and CI config. It fixes failures and reruns. If the repo has no static checks or no tests, record them as skipped.

9. Push the integration branch and open a draft PR that closes the spec and tickets.

10. Use a **verification subagent** to exercise the new or changed behaviour, UI or backend, end to end in an environment running the integration branch's code: preview (wait for it to deploy), else tst, else local dev. It saves screenshots of visual changes to a temporary directory outside the repo; show them only in your final response. Have blockers fixed once by a fresh **implementer subagent**, rerun the affected checks, push, and verify once more. If no environment or tool is available, record it as skipped.

11. Call the Skill tool with `pr` to write the body, keeping the closing references and naming anything that failed or was skipped. Comment the code review's reports on the PR. Wait for any CI on it to finish, and have failures fixed once by a fresh **implementer subagent**. Mark it ready only if CI is green and the checks and live verification each passed or were skipped as unavailable. Otherwise leave it draft and report the blockers.

12. Clean up all **implementer subagent** worktrees.
