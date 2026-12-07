# CLAUDE.md

Hugo site for https://neartao.com (theme PaperMod). Pushing to `origin` publishes the site, so
push only when the owner asks.

## Sample pack pages
- `content/licenses/<release-id>/index.md` is **generated** by the sibling repo
  `~/repos/git/nt-sample-tags`: `nts release license-page releases/<id>.yaml --strict --out ...`.
  Never edit it here; change `licenses/*.txt` or the release YAML there and regenerate. The
  text must stay identical to the LICENSE.txt shipped in each zip, and the URL must not change,
  because shipped zips link to it.
- `content/packs/<release-id>/index.md` is hand-written: where to get each pack. Shipped zips
  link to it too (`links.products`), so keep the URL stable.

## Handoffs and coordination (nt-pm)
Cross-project priorities live in `~/repos/git/nt-pm` (PLAN.md, SPEC.md); shared rules in
`../nt-pm/RULES.md`. Work happens in this repo's own sessions; nt-pm coordinates through these
files (process agreed with the author, 2026-12-07):
- **`handoff/TASK.md`** (local, never committed): the current task, written by nt-pm or by the
  previous session. **At the start of every session**, read it if it exists and check it
  against nt-pm's PLAN.md and nt-socials' PLAN Track W (the site's backlog lives there for now). If they disagree, ask the author; until then the plan wins. Note the
  difference in the log.
- **`handoff/LOG.md`** (committed): append a dated entry at the end of each session: what was done,
  tests run, commits, open questions, and anything out of step with TASK.md or the plan.
  nt-pm reads it for status.
- **Plan checkmarks:** when a step finishes, mark it done in the plan that holds the step (✅ and the date) in
  the same commit as the work, so the plan stays the true state.
- **Finishing a task:** replace TASK.md with the next task (or delete it) and say so in the log.
- **Other repos:** don't change them from here. Write what another repo needs in the log (or
  ask the author); nt-pm passes it on.
- **Pushing `main` publishes the site.** Never push; commit on a branch and the author
  merges and pushes.
