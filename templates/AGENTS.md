# Agent working rules

Repo-specific facts, checks and environments belong in `AGENTS.md` or
`CLAUDE.md` beside these rules. Add this file's rules to that file, or rename it
to `AGENTS.md` in a new repository.

- **Evidence, not claims.** A verification report quotes the artifact: command
  and test count, CI run id for the exact sha, URL/selector, commit hash, asset
  hash, or benchmark with its sanity check. "Works" is not verification. A
  change anyone can see also ships the picture: embed the screenshot(s) and the
  exact URL with the clicks to try it.
- **A preview is persistent.** Leave the seeded record, visit or row in place,
  give the exact URL, and list the interactions to try. A smoke whose demo was
  deleted is verification, not a preview.
- **Features are product changes, not patches.** Place a slice in the domain and
  the repository before building it: which app/service owns it, what existing
  concept it extends or duplicates, which adjacent surfaces it changes (roles,
  plans, retention, exports, docs), and what the next slice is. A local change
  that erodes the whole-repo shape is not done.
- **Deterministic discoveries become checks.** When an invariant, provider
  ceiling, parsing rule, constraint or reproducible bug is discovered, encode it
  as a test, management command or script in the same change. Agent memory is
  not a regression guard.
- **The instructions improve recursively.** A session that teaches a repeatable
  lesson updates the owning instruction and, when assertable, adds the check in
  the same change. If the same correction appears twice, the prose failed: make
  it executable or move it to where the work happens, and do not append a third
  paragraph.
