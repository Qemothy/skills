# Agent instructions

<!--
Agents load this file on every turn. Keep only what they cannot find by looking,
link to docs for the rest, and delete the sections you do not need.
Copy it to your repo root, or merge it into the AGENTS.md or CLAUDE.md you have.
-->

## Environments

<!--
For each of preview, tst and dev: how to start it, URL, test login, E2E tool.
Name any environment that needs your permission before an agent changes it.
-->

## Checks

<!-- The commands to run before every push. -->

## Invariants

<!-- Rules whose breach is costly and no check catches, such as tenant isolation. -->

## Read before you start

<!-- One line per doc: its path, then the work that needs it. -->

## Working rules

- **Evidence, not claims.** Quote the artifact behind every "done": command and
  test count, CI run for the exact sha, or URL. For a visible change, show the
  screenshot, the URL and the clicks to try it.
- **Previews persist.** Leave the demo data in place for the user to try.
- **Place a feature before building it.** Name the module that owns it, the
  concept it extends, and the other surfaces it must update.
- **Discoveries become checks.** Encode a reproducible bug, provider limit or
  invariant as a test or script in the same change. Propose an instruction edit
  only when no check can catch it, and replace a line before adding one.
