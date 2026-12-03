<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
  <img alt="Alpha Solutions AI Skills: free, open-source add-ons for the AI assistant you already use" src=".github/assets/banner-light.svg" width="100%">
</picture>

<br>
<br>

[![License](https://img.shields.io/github/license/alphasolutionsrepo/ai-skills?color=2e8555)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-0b5fd8)](https://agentskills.io)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20%C2%B7%20ChatGPT%20%C2%B7%20Gemini-101b2d)](#get-started-in-two-minutes)
[![No code](https://img.shields.io/badge/no%20code-plain%20text-6b7280)](#what-is-this)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-1c5cab)](CONTRIBUTING.md)

**Free, open-source add-ons for the AI assistant you already use, with instructions anyone can follow.**

[Skills](#skills) · [Get started](#get-started-in-two-minutes) · [How it works](#how-it-works) · [Contributing](CONTRIBUTING.md) · [Alpha Solutions](https://www.alpha-solutions.com)

</div>

---

## What is this?

Alpha Solutions builds and maintains business software. This is where we share the AI helpers we write along the way.

Each one is a **skill**: a plain-text set of instructions that teaches your assistant to do one job well. You can open any skill and read exactly what it tells your assistant to do.

## Skills

<table>
  <tr>
    <td width="100%" valign="top">
      <h3>🧭 Readiness Assistant</h3>
      Get your business organized for security and software updates, in plain language.
      <br><br>
      <b>Build my plan</b> asks a few questions and writes a short readiness plan: what matters most, what you run, who owns it, key dates and a budget checklist.
      <br>
      <b>What's new</b> checks official sources such as NIST, CISA and the UK's NCSC, and tells you what changed and whether it affects you.
      <br><br>
      <a href="plugins/readiness-assistant/README.md"><b>Read the guide →</b></a> &nbsp;·&nbsp; <a href="prompt/readiness-assistant-prompt.md">Copy-and-paste version</a>
    </td>
  </tr>
</table>

More skills will be added here as we publish them.

## Why use these

<table>
  <tr>
    <td width="50%" valign="top">🙋 <b>Made for non-specialists</b><br>Written for business owners and managers. No jargon, and "I don't know" is always an acceptable answer.</td>
    <td width="50%" valign="top">📋 <b>Nothing to install</b><br>Every skill has a copy-and-paste version that works in a normal chat.</td>
  </tr>
  <tr>
    <td valign="top">🔍 <b>Nothing hidden</b><br>Skills are plain text with no code. Read them before you use them.</td>
    <td valign="top">🧱 <b>Honest about limits</b><br>Each skill says what it does not do, and none asks for passwords or customer data.</td>
  </tr>
  <tr>
    <td valign="top">🔗 <b>Sources you can check</b><br>Facts come with a link to the organization that published them and a "last verified" date.</td>
    <td valign="top">🔓 <b>Open format</b><br>Built on the <a href="https://agentskills.io">Agent Skills</a> standard, so you are not tied to one AI provider. MIT licensed.</td>
  </tr>
</table>

## Get started in two minutes

### 1. Copy and paste (works almost anywhere)

1. Open a skill's file in the [`prompt`](prompt) folder and copy all of it.
2. Start a new chat in Claude, ChatGPT, Gemini or another assistant.
3. Paste and send. The assistant takes it from there.

### 2. Or install it in Claude

Installing keeps a skill available in every conversation.

**Claude app:** open **Plugins** → **Add** → **Add marketplace**, and enter:

```
alphasolutionsrepo/ai-skills
```

Then install the skill you want from the list.

**Claude Code:**

```
/plugin marketplace add alphasolutionsrepo/ai-skills
/plugin install readiness-assistant@alpha-solutions
```

## How it works

```mermaid
flowchart LR
  Y["You<br/>a question in plain words"] --> A["Your AI assistant<br/>Claude · ChatGPT · Gemini"]
  S["A skill from this repository<br/>plain-text instructions"] --> A
  A --> O["A useful result<br/>a plan · an update · next steps"]
```

A skill does not add software to your computer. It gives your assistant a method to follow: which questions to ask, what to produce, and what to leave to a specialist.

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
