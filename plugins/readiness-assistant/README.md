<div align="center">

# 🧭 Readiness Assistant

**Get your business organized for security and software updates, using the AI assistant you already have.**

[![License](https://img.shields.io/github/license/alphasolutionsrepo/ai-skills?color=2e8555)](../../LICENSE)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20%C2%B7%20ChatGPT%20%C2%B7%20Gemini-101b2d)](#start-in-two-minutes)
[![No code](https://img.shields.io/badge/no%20code-plain%20text-6b7280)](skills/readiness-assistant/SKILL.md)
[![Free](https://img.shields.io/badge/price-free-0b5fd8)](../../LICENSE)

[Start in two minutes](#start-in-two-minutes) · [What you get](#what-you-get) · [What it does not do](#what-it-does-not-do) · [All skills](../../README.md)

</div>

---

> **You cannot control the announcements. You can control how ready you are.**

Security updates and deadlines are arriving faster than they used to. This assistant helps a business owner or manager get organized for them, in plain language, without needing to be an IT specialist.

Shared free by [Alpha Solutions](https://www.alpha-solutions.com).

## Start in two minutes

1. Open **[the copy-and-paste version](../../prompt/readiness-assistant-prompt.md)** and copy all of it.
2. Start a new chat in Claude, ChatGPT, Gemini or another assistant.
3. Paste, send, and answer **"Build my plan"** or **"What's new"** when it asks.

There is nothing to install, and it works for that one conversation. To keep it permanently, see [Install it in Claude](#install-it-in-claude).

## What you get

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📝 Build my plan</h3>
      A short interview, then a four-page readiness plan:
      <br><br>
      1. <b>What matters most</b>, ranked<br>
      2. <b>What you run</b>, and who looks after it<br>
      3. <b>Who owns this</b>, and how they work<br>
      4. <b>Dates and budget</b>: what to put on the calendar and what to set money aside for
      <br><br>
      It ends with three things to do this week.
    </td>
    <td width="50%" valign="top">
      <h3>📡 What's new</h3>
      A check of official sources, such as NIST, CISA and the UK's National Cyber Security Centre, plus the providers you use.
      <br><br>
      For each item you get:
      <br><br>
      • what changed, in plain words<br>
      • the date and a link to the original<br>
      • whether it is official, from a provider, or press<br>
      • whether it affects your systems
    </td>
  </tr>
</table>

### What a plan looks like

```
Page 1: What matters most

Rank  System            Why it ranks here
1     Online store      Customers log in over the internet, it holds their
                        details, and we cannot take orders without it.
2     Order tracking    Custom-built in 2019 and looked after by one person.
                        Customers log in to it.

Do these three things this week
1. Name one person as the owner of security and software updates.
2. Ask your website host whether certificate renewal is automatic.
3. Put a budget line for upgrades into January's planning.
```

## Things to try

| Say this | What happens |
|---|---|
| "Help me get my business ready for security updates." | It starts the interview for your plan. |
| "What's new in security this week? We use Shopify and Microsoft 365." | It checks the official sources and your providers. |
| "I saw a headline about the NSA and encryption. What should I do?" | A short, calm answer about who it applies to, then an offer to build your plan. |

## What it does not do

- **It is not a security audit.** It organizes what you tell it and cannot see your systems, so it will not say that something is secure or compliant.
- **It does not give encryption or legal advice.** It points you to the right kind of specialist.
- **It never needs passwords, access codes or customer data.** Do not paste them in.
- **It does not estimate costs.** It lists the budget lines and tells you who can give you figures.

## Install it in Claude

Installing keeps the assistant available in every conversation.

**Claude app:** open **Plugins** → **Add** → **Add marketplace**, and enter:

```
alphasolutionsrepo/ai-skills
```

Then install **readiness-assistant** from the list.

**Claude Code:**

```
/plugin marketplace add alphasolutionsrepo/ai-skills
/plugin install readiness-assistant@alpha-solutions
```

Then ask: "Help me get my business ready for security updates."

**Other assistants that support [Agent Skills](https://agentskills.io):** copy the folder [`skills/readiness-assistant`](skills/readiness-assistant) into your assistant's skills folder. If your assistant has no way to add a skill, use the copy-and-paste version.

## Check before you rely on it

- **The dates have a "last verified" stamp.** See [known-dates.md](skills/readiness-assistant/references/known-dates.md). Rules change, so confirm a date at its source before you plan around it.
- **"What's new" needs web access.** If your assistant cannot browse the web, it will say so and give you the sources to check yourself.
- **Read your AI provider's data terms** before sharing details about your business.
- **An AI assistant can make mistakes.** Treat the plan as a starting point and have the people who maintain your systems confirm the details.

You can read exactly what the assistant is told to do in [SKILL.md](skills/readiness-assistant/SKILL.md).

## Feedback

Suggestions and corrections are welcome. [Open an issue](https://github.com/alphasolutionsrepo/ai-skills/issues/new) or a pull request, especially if a source link has moved or a date has changed.

## License

[MIT](../../LICENSE) © [Alpha Solutions](https://www.alpha-solutions.com)
