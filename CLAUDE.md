# Design system

Tokens (`globals.css`) and the rules for humans and coding agents (`DESIGN.md`, `RULES.md`). Read
`README.md` first, then the sections of `DESIGN.md` your change touches.

- **This repo is public**, and so are its issues, pull requests and comments: nothing private in them.
- `npm run check` is the one definition of the checks; CI runs the same. There are no dependencies and
  no lockfile: skip `npm ci`.
- There is no app and no page here, so no screenshots (`UI: no`).
- Every change to `globals.css`, `DESIGN.md` or `RULES.md` is a release: add an entry to `CHANGELOG.md`
  and bump `version` in `package.json` and in the README's install and tag commands. Patch for a fix,
  minor for an addition. Renaming or removing something breaks the consuming projects: ask the owner first.
- Agents cannot change Figma from a factory job. Mark what is missing there as *spec, Figma pending*,
  as `DESIGN.md` already does.
- The owner tags the release after the merge (`README.md`, "Changing the design system"). Consuming
  projects stay on their old tag until someone updates it there.

## Software factory

An issue labeled `factory` goes through intake, build and review and ends as a pull request.

- **Nothing goes to `main` directly**, from the factory or from an interactive session: branch, pull
  request, and the owner merges it. Nothing merges on its own here (`RISK: human`).
- Labels: `factory` (build this), `factory:needs-info` (a question waits for the owner),
  `factory:needs-human` (a pull request waits for the owner), `factory:auto` (the reviewer passed it;
  the workflow turns it into `factory:needs-human`), `factory:proposal` (a proposal; built only once
  the owner adds `factory`).
- The result counts: no walkthroughs or lessons, a short plain summary in the pull request.
