<div align="center">

# Alpha Solutions AI Skills

**Free, open-source add-ons for the AI assistant you already use, with instructions anyone can follow.**

[Alpha Solutions](https://www.alpha-solutions.com) · [What's available](#whats-available) · [How to use one](#how-to-use-one) · [Contributing](CONTRIBUTING.md)

</div>

---

## What is this?

Alpha Solutions builds and maintains business software. This repository is where we share the AI helpers we write along the way, so that anyone can use them with Claude, ChatGPT, Gemini or another assistant.

Each one is a **skill**: a plain-text set of instructions that teaches an assistant how to do one job well. There is no code to run and nothing hidden. You can open any skill and read exactly what it tells your assistant to do.

- **Made for people who are not IT specialists.** Every skill comes with a copy-and-paste version that needs no installation.
- **Honest about limits.** Each skill says what it does not do, and none of them asks for passwords or customer data.
- **Built on an open format.** Skills follow the [Agent Skills](https://agentskills.io) standard, so they are not tied to one AI provider.

## What's available

| Skill | What it helps with | Guide |
|---|---|---|
| **Readiness Assistant** | Getting a business organized for security and software updates. It builds a short readiness plan (what matters most, what you run, who owns it, dates and budget) and checks official sources for what's new. | [Read the guide](plugins/readiness-assistant/README.md) |

More will be added here as we publish them.

## How to use one

### The quick way: copy and paste

This works in almost any assistant.

1. Open the skill's file in the [prompt](prompt) folder and copy all of it.
2. Start a new chat in your assistant, paste, and send.

The assistant follows the instructions for that one conversation.

### Install in Claude

Installing keeps a skill available in every conversation.

**Claude app:** open **Plugins**, choose **Add**, then **Add marketplace**, and enter `alphasolutionsrepo/ai-skills`. Then install the skill you want from the list.

**Claude Code:**

```
/plugin marketplace add alphasolutionsrepo/ai-skills
/plugin install readiness-assistant@alpha-solutions
```

### Other assistants

Each skill's guide explains what to copy and where. If your assistant has no way to add a skill, use the copy-and-paste version.

## Before you rely on a skill

- **An AI assistant can make mistakes.** Treat what it produces as a starting point and have the right person confirm the details.
- **Check your AI provider's data terms** before sharing details about your business.
- **Never paste passwords, access codes or customer data** into an assistant. None of these skills needs them.

## Repository layout

```
ai-skills/
├── plugins/                      One folder per skill, packaged as a Claude plugin
│   └── readiness-assistant/
│       ├── README.md             The guide for this skill
│       └── skills/               The skill itself: SKILL.md and its reference files
├── prompt/                       Copy-and-paste versions, one file per skill
└── .claude-plugin/               Lets Claude list this repository as a plugin source
```

## Contributing

Corrections and suggestions are welcome, especially if a source link has moved or a date has changed. [CONTRIBUTING.md](CONTRIBUTING.md) explains how. For security issues, follow [SECURITY.md](SECURITY.md) and do not open a public issue.

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md) code of conduct.

## License

[MIT](LICENSE) © [Alpha Solutions](https://www.alpha-solutions.com)
