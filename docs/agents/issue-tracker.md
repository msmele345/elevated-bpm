# Issue tracker: Markdown in this repo

Tickets and specs are markdown files under `docs/`, not GitHub issues.

- **Tickets:** v3 tickets are `docs/issues/v3-acid-groove/NN-slug.md`, with IDs
  like `EB3-07a`. v2 tickets sit directly in `docs/issues/NN-slug.md`, with IDs
  like `EB2-05`. A letter marks a slice of a split ticket or one added in
  between.
- **Track README:** each track's `README.md` holds the ticket order, the
  ProjectState version ledger and the conventions every ticket follows. Read it
  with the ticket.
- **Specs:** `docs/specs/`: `sp-04-sampler.md` (v2) and
  `v3-groove-bank-acid.md` (v3).
- **v1:** has no tickets. Its phases are in `plans/elevated-bpm-v1.md`.
- **Defects:** `docs/defects/<slug>.md`.

## Finding the ticket and spec behind a change

1. **From a branch:** match it against the `> Branch:` line in the ticket
   headers. `feat/acid-groove-<NN>-<slug>` is ticket `NN` in
   `docs/issues/v3-acid-groove/`.
2. **From a commit:** look for the ID: `(EB3-07a)` is ticket `07a` in the v3
   track. Some commits name the track instead (`feat: acid groove 06 phone
   reflow (#74)`). The `(#74)` is the pull request, not an issue.
3. **From a ticket:** its `> Spec stories:` line, if it has one, names the user
   stories. The track README's `> Source spec:` line names the spec.

If none of these finds a ticket, ask.

## Ticket format

- A quoted header: `Track`, `Blocked by` (`Depends on` in v2), `Blocks`,
  `Branch` and, where the ticket has them, `Spec stories`.
- In v3, `## What to build`, then `## Scope` split into `In` and `Out (and
  where it lands)`. Use this shape for new tickets.
- `## Acceptance criteria`: a checkbox list. Tick a box only with evidence: what
  was built, the test that proves it, and what in-browser checks measured.

## When a skill says

- **"Publish to the issue tracker":** write one file per ticket to
  `docs/issues/<track>/`, blockers first, with a track `README.md`. Write a spec
  to `docs/specs/<name>.md`. This replaces the `.scratch/` folder some skills
  default to.
- **"Fetch the ticket":** read the file, its track README, then the spec.
- **"Comment on the issue":** add it under a `## Comments` heading at the end of
  the ticket.
