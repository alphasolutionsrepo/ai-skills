# Contributing to Alpha Solutions AI Skills

Thanks for your interest in contributing. The skills here are plain text, so you do not need to be a developer to help.

## Ways to help

- **Report something wrong.** A source link that has moved, a date that has changed, or an instruction the assistant misreads. [Open an issue](https://github.com/alphasolutionsrepo/ai-skills/issues/new) and say which skill, which assistant you used, and what happened.
- **Suggest an improvement.** Tell us what you asked, what the assistant did, and what you expected.
- **Propose a change.** Open a pull request with your edit.

## How a skill is organized

Each skill lives in `plugins/<name>/skills/<name>/`:

- `SKILL.md` holds the instructions the assistant follows.
- `references/` holds supporting material the instructions point to, such as templates and source lists.

Each skill also has a copy-and-paste version in `prompt/`. It contains the same instructions in a single file, so a change to a skill must be made in both places.

## What we look for in a change

- **Plain language.** The people using these skills are usually not technical. Avoid jargon, and explain any term you cannot avoid.
- **Sources for facts.** A date, rule or requirement needs a link to the organization that published it. Update the "last verified" date when you check one.
- **No overpromising.** A skill must not claim that something is secure, compliant or guaranteed.
- **No code and no secrets.** Skills in this repository are instructions only, and must never ask a user for passwords, keys or customer data.
- **Try it first.** Run your change in at least one assistant and say in the pull request which one and what you asked.

## Review

A maintainer from Alpha Solutions reviews every pull request. We may ask for changes or make small edits before merging.

By contributing, you agree that your contribution is licensed under the [MIT License](LICENSE). This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md) code of conduct.
