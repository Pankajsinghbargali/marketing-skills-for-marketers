# Contributing to Marketing Skills for Marketers

Thanks for your interest in improving this repository. It is maintained by **Pankaj Singh** (Performance & Growth Marketer since 2018, Founder, Bargali AI) and built from real campaign work — contributions that keep it practical are welcome.

## What this repo contains

81 original AI agent skills for marketing work, organised in `skills/<skill-name>/` (each with `SKILL.md` and `skill.yaml`), plus `INDEX.md` (the category index) and `TOOLS.md` (the tool field guide).

## How to contribute

1. **Open an issue first** for anything bigger than a typo — use the Bug report or Feature request template so we agree on the change before you write it.
2. **Fork** the repository and create a branch from `main` (for example `fix/tools-pricing` or `add/new-skill-name`).
3. **Make your change** following the structure already used in the repo:
- A new skill goes in its own `skills/<skill-name>/` folder with a `SKILL.md` playbook and a `skill.yaml` whose `name`, `title`, `description` and `category` match the skill.
- Add the skill to the correct category section in `INDEX.md` in the same PR — the index and the folders must never drift apart.
- Tool changes go in `TOOLS.md`: one row per tool comparison, with the price, its check date and an honest fit verdict.
4. **Check your work** — click every link you add, re-check any price or platform fact you touch, and preview the Markdown.
5. **Open a pull request** against `main` using the PR template. One topic per PR keeps review fast.

## Style notes

- Every skill must read like a working playbook from a live campaign floor — steps, checks and decision rules, not theory.
- Keep descriptions in `skill.yaml` to one honest line, the way the existing 81 skills do.
- Write in simple, direct language. Practical steps over theory.
- Never add credentials, API keys, client data or personal information.
- Prices and platform details go stale — always date-stamp what you check.

## License

By contributing, you agree that your contribution is released under the MIT License of this repository.
