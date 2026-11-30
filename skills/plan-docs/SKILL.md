---
name: plan-docs
description: Where specs, design docs and implementation plans go and how they are shared - outside the repo, as markdown plus a published HTML artifact linked from the tracking issue. Use whenever writing or revising a spec, design or plan, including from superpowers brainstorming or writing-plans (this overrides their docs/superpowers/... default).
license: MIT
---

# plan-docs

Specs and plans are working documents for one thread of work. They belong to
its issue, not to the repo's history.

## Writing one

1. Write the markdown to `~/.claude/plans/<repo>/<YYYY-MM-DD>-<topic>.md`.
   Never commit it, and never write it under `docs/superpowers/` or anywhere
   else in the repo.
2. Write an HTML rendering next to it: same basename, `.html`.
3. Publish the HTML with the Artifact tool (`file_path` set to the `.html`
   file). Its result gives the artifact URL.
4. Comment the artifact link on the thread's issue as a milestone ("spec
   approved: <link>", "plan written: <link>"). Comment, don't edit the issue
   body.

## Revising one

Edit the markdown, regenerate the HTML, and republish the same HTML file path
with the Artifact tool so the artifact link stays stable. From a later
session, pass the existing artifact URL (from the issue comment) as `url`. Comment on the issue only for a milestone
(approved, replanned), not for every edit.
