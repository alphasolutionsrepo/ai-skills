# Readiness Assistant

A free add-on for your AI assistant that helps you get organized for security and software updates. It is written for business owners and managers, not IT specialists.

Shared by [Alpha Solutions](https://www.alpha-solutions.com).

## What it does

**Build my plan.** The assistant asks a few plain-language questions about your business and the software it depends on, then writes a short readiness plan:

1. What matters most, ranked
2. What you run, and who looks after it
3. Who owns this, and how they work
4. Dates to put on the calendar, and a budget checklist

It ends with three things to do this week.

**What's new.** The assistant checks official sources such as NIST, CISA and the UK's National Cyber Security Centre, plus the providers you use. It tells you what changed, links to every original, and says whether it affects your systems.

## What it does not do

- It is not a security audit. It organizes what you tell it and cannot see your systems, so it will not tell you that something is secure or compliant.
- It does not give encryption or legal advice.
- It never needs passwords, access codes or customer data. Do not paste them in.

## How to use it

### The quick way: copy and paste

This works in Claude, ChatGPT, Gemini and most other assistants, with nothing to install.

1. Open [prompt/readiness-assistant-prompt.md](../../prompt/readiness-assistant-prompt.md) and copy all of it.
2. Start a new chat in your assistant, paste, and send.
3. Answer "Build my plan" or "What's new" when it asks.

The assistant follows these instructions for that one conversation. Paste again when you start a new chat.

### Install it in Claude

Installing keeps the assistant available in every conversation.

**Claude app**

1. Open **Plugins**, choose **Add**, then **Add marketplace**.
2. Enter `alphasolutionsrepo/ai-skills`.
3. Install **readiness-assistant** from the list.

**Claude Code**

```
/plugin marketplace add alphasolutionsrepo/ai-skills
/plugin install readiness-assistant@alpha-solutions
```

Then ask: "Help me get my business ready for security updates."

### Other assistants that support Agent Skills

The skill follows the open [Agent Skills](https://agentskills.io) format. Copy the folder [`skills/readiness-assistant`](skills/readiness-assistant) into your assistant's skills folder. If your assistant has no way to add a skill from a folder, use the copy-and-paste version above.

## Check before you rely on it

- **The dates have a "last verified" stamp.** See [known-dates.md](skills/readiness-assistant/references/known-dates.md). Rules change; confirm a date at its source before you plan around it.
- **"What's new" needs web access.** If your assistant cannot browse the web, it will say so and give you the list of sources to check yourself.
- **Read your AI provider's data terms** before sharing details about your business.
- **An AI assistant can make mistakes.** Treat the plan as a starting point and have the people who maintain your systems confirm the details.

The skill is plain text with no code, so you can read exactly what it tells your assistant to do: start with [SKILL.md](skills/readiness-assistant/SKILL.md).

## Feedback

Suggestions and corrections are welcome. Open an issue or a pull request, especially if a source link has moved or a date has changed.

## License

[MIT](../../LICENSE) © [Alpha Solutions](https://www.alpha-solutions.com)
