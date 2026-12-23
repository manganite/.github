# <Project name>

<One sentence: what it is. Everything else is in README.md.>

## Commands
- Build: `<…>`
- Test: `<…>`

## Rules
- Conversation in German; everything in the repository in English.
  <German-audience project: replace with "Conversation and repository in German; code in English.">
- <Only lasting rules and pitfalls that the code does not show.>

## Read when needed
<Delete if there is no GUIDE.md.>
- Before changing code or behaviour, read `GUIDE.md` (binding rules of the project).

## Way of working
- Open work, ideas, bugs and questions are GitHub issues; larger work is an `epic` issue.
- An issue labelled `idea` is not commissioned: implement it only on the maintainer's word.
- No TODO, STATUS or BACKLOG files.
- One PR, one item. A PR that changes a rule changes this file too.
- Ask when something is unclear; say so when you do not know.
- A question that would change the plan or a rule goes to the maintainer with options and a recommendation.
- Never commit to `main`. Merging, releases and publishing only on the maintainer's OK.
- A new runtime dependency only with the maintainer's consent.
- Public repository: nothing private; commit with the GitHub noreply address.

## Review
Tiers: none (CI only), normal (review of the diff), thorough (independent agent); when in doubt, the
higher one. Review the change only; note the last reviewed commit in the PR and start a follow-up
there. What was already there becomes an issue.
Thorough here: <paths or kinds of change, e.g. computed results, public API, rules, deployment>.
