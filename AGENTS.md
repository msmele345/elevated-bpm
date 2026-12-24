## WHAT — Stack & Structure
- Project Name: elevated BPM
- React 19 SPA
- Vercel for Hosting
  **One-liner:** A learning-focused web app for making techno, built as a visually stunning,
  hardware-styled groovebox that is playable from the first click, with a
  goal-checked curriculum woven into the live instrument.
- CI/CD: Github Actions

# Project Concept:
See @CONCEPT.md

# Project Plan:
- Tickets and specs: `docs/agents/issue-tracker.md` says where they live and how to find the ones behind a branch or PR.
- `plans/elevated-bpm-v1.md`: the finished v1 plan. Read it when you need v1's architectural decisions or the reason behind a v1 phase, not for current scope.

## Agent Orientation
- Source of truth order: the active ticket and the spec it names for current scope, `CONCEPT.md` for project context, `docs/PRD.md` for product intent, `GLOSSARY.md` for what each domain term means.
- Keep phase work scoped to the named acceptance criteria. Do not implement later-phase matrix cells or UI behavior unless the AC explicitly requires it.

## Cadences to follow:
1. TDD on any new feature code or bug fixes. Use Test Driven Development whenever possible. See the /tdd skill.
2. Red green refactor. Reference the /tdd skill and follow it
3. Keep `GLOSSARY.md` current. Read it before naming a type, a UI label, or a term in a spec or issue, and use the word it gives. When your change introduces, renames, or redefines a domain term, update `GLOSSARY.md` in the same change, following the maintenance rules at the top of that file. When a `[v3 spec]` (or later) term ships, drop its tag and correct the definition to match what was built.

# Git Strategy and Instructions
- Create feature branches off of develop for each new feature or task. Name branches using the format `feat/short-description` (e.g., `feat/spotify-integration`).
- Git Strategy is Git Flow with the following branches:
    - `main` - production ready code
    - `develop` - latest development code, merged from feature branches
    - `feat/*` - individual feature branches created from develop, merged back into develop when complete
    - `release/*` - created from develop when preparing for a release, merged into main
- PRs should be used to merge feature branches into develop, and release branches into main. PRs should be reviewed and approved by me before merging.
- Use Squash and Merge for all PRs to keep a clean commit history.
- Commit messages should follow best practices and use the format: (feat:, chore:, fix:, docs:, refactor:) Examples:
    - `feat: add new widget for genre breakdown`
    - `chore: minor tasks like updating dependencies or fixing typos`
    - `fix: resolve bug in Spotify API integration`
    - `docs: update README with setup instructions`
    - `refactor: service layer redesign`