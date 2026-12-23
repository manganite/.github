# Project standard

How my repositories are managed, and the shared issue and pull request templates.
A repository with its own templates or rules keeps those.

| Path | What |
|---|---|
| `.github/` | default issue forms and pull request template |
| `repo-template/` | `AGENTS.md` and `CLAUDE.md` to start a repository with; fill in the `<…>` |

## Project types

| Type | What the repository has |
|---|---|
| Active | README, AGENTS.md, CLAUDE.md, issues, PR template, CI; CHANGELOG if it has releases |
| Occasional | README, issues |
| Dormant | archived |

## Where things go

| What | Where |
|---|---|
| Open work, ideas, bugs, questions | issues |
| Larger work | an `epic` issue with phases and acceptance criteria |
| Reasons for decisions | the issue or pull request |
| Lasting rules | `AGENTS.md` |
| What the project is, how to build it | `README.md` |
| Changes per version | `CHANGELOG.md` |

No TODO, STATUS or BACKLOG files. One pull request, one item.
An issue labelled `idea` is not commissioned: it is implemented only on the maintainer's word.

## Way of working

- Ask when something is unclear; say so when you do not know.
- A question that would change the plan, a rule or a convention goes to the maintainer with options
  and a recommendation.
- Never commit to `main`: a branch, then a pull request.
- Merging, releases, tags and publishing only on the maintainer's OK.
- A new runtime dependency only with the maintainer's consent.
- Public repositories: nothing private; commit with the GitHub noreply address.

## Review before a pull request is handed over

When in doubt, the higher tier. Each repository names in its `AGENTS.md` what is "thorough" there.

| Tier | What | Check |
|---|---|---|
| None | typos, wording, dependency patches | CI only |
| Normal | code, features, fixes | one review of the diff (`/code-review medium` in Claude Code) |
| Thorough | computed results, public API, rules, release and deployment, deleting or moving content | an independent agent given only repository, branch and purpose, or `/code-review high` |

The change is reviewed, not the project (`git diff main...HEAD`): reading around it is fine, findings
are only about what it causes or breaks. A follow-up review starts at the last reviewed commit, noted
in the pull request. What was already there becomes an issue. Full audits only on request.

## AGENTS.md and GUIDE.md

- `AGENTS.md` is the source of the project rules; `CLAUDE.md` contains `@AGENTS.md`. No symlink.
  Codex does not document `@` imports, so what every agent needs is written in `AGENTS.md` itself.
- `AGENTS.md` holds what every session needs: commands, way of working, a few rules, pointers.
  Aim for under 200 lines.
- `GUIDE.md` holds the detailed binding rules; add it only when `AGENTS.md` gets too long.
  A single topic (releases, literature) goes into its own file in `docs/`.
- Point to them in words and say when ("Before changing …, read GUIDE.md"). `@GUIDE.md` in
  `CLAUDE.md` loads the file into every session; do that only if it is nearly always needed.
- A pointer can be overlooked: what must never be violated is in `AGENTS.md`, or is checked by a
  test or CI.

## Labels

`bug`, `enhancement`, `idea` (not commissioned), `epic`; special cases per repository.
GitHub does not create `idea` and `epic` by itself, and a form sets a label only if the
repository has it.

## Overview across repositories

One GitHub Project with the columns `Next`, `Now` (at most one item), `Done` and `Later`.

## Language

English by default; German for projects with a German-speaking audience (code in English).
Existing content is not translated.
