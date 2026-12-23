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
- One PR, one item. A PR that changes a rule changes this file too.
- A question that would change the plan or a rule goes to the maintainer with options and a recommendation.
- Never commit to `main`. Merging, releases and publishing only on the maintainer's OK.
- A new runtime dependency only with the maintainer's consent.

## Review
Tiers: none (CI only), normal (review of the diff), thorough (independent agent); review the change
only. Thorough here: <paths or kinds of change, e.g. computed results, public API, rules, deployment>.
