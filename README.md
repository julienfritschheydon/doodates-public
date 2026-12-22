# DooDates — find the best date, together

**DooDates** is an online date-poll tool for scheduling events. Create a poll by hand or by describing
your event in plain language to the built-in AI assistant, share the link, and participants vote
**without creating an account**. DooDates highlights the best date.

🌐 [doodates.com](https://doodates.com/en) · 🇫🇷 [Français](https://doodates.com/) · 🇪🇸 [Español](https://doodates.com/es)
· 📖 [Documentation](https://doodates.com/en/docs) · 🧭 [Features by plan](https://doodates.com/en/docs/features)
· ▶️ [Live demo](https://doodates.com/en/demo) · 💶 [Pricing](https://doodates.com/en/pricing)

> This repository contains documentation only. The DooDates source code is not public.

## What you can do

| Feature | Discovery (no account) | Free account | Solo (paid) |
|---|:-:|:-:|:-:|
| Create date polls by hand (dates and time slots) | ✅ | ✅ | ✅ |
| Participants vote without an account, unlimited | ✅ | ✅ | ✅ |
| Create a poll by chatting with the AI | trial | trial | ✅ (fair use) |
| Dashboard and email notifications | ✅ | ✅ | ✅ |
| Edit a poll after sending it | ✅ | ✅ | ✅ |
| CSV export | ✅ | ✅ | ✅ |
| PDF, JSON and Markdown exports | — | — | ✅ |
| Reusable participant groups | — | limited | ✅ |
| Recurring polls and automatic reminders | — | — | ✅ |
| Active polls / data retention | limited | limited | unlimited |

Exact limits and prices are on the [pricing page](https://doodates.com/en/pricing), which is the
reference; every feature and limit is listed on the [features by plan](https://doodates.com/en/docs/features) page.
Try it first with the [live demo](https://doodates.com/en/demo) (no account, nothing saved). Installable on Android and iOS as a web app, in every plan. Available in English, French and
Spanish.

## Use DooDates from your AI assistant

**MCP server (remote connector):** `https://doodates.com/mcp`

| Tool | What it does |
|---|---|
| `create_date_poll` | Creates a date poll; returns the voting link and the private admin link |
| `get_poll_results` | Reads votes and the best dates |
| `close_poll` | Closes or reopens a poll |

Setup guide: [doodates.com/en/ai](https://doodates.com/en/ai).

**Without a connector — pre-filled link.** It opens the editor already filled in; the user reviews and
publishes (nothing is created when the link is opened):

```
https://doodates.com/new?title=Team%20meeting&dates=2027-01-11,2027-01-12&slots=09:00-10:00,14:00-15:00&lang=en
```

| Parameter | Rule |
|---|---|
| `title` (required) | 1–120 characters, URL-encoded |
| `dates` (required) | `YYYY-MM-DD`, comma-separated, at most 31, future, within 18 months |
| `slots` | `HH:MM-HH:MM`, comma-separated, applied to every date (max 6 per date) |
| `times` | per-date slots `YYYY-MM-DD@HH:MM-HH:MM`; takes precedence over `slots` |
| `description`, `lang`, `src` | 500 characters; `fr`/`en`/`es`; `claude`, `chatgpt`, `lechat`, `gemini`, `perplexity`, `other` |

Machine-readable summary: [doodates.com/llms.txt](https://doodates.com/llms.txt); full documentation as plain text:
[doodates.com/llms-full.txt](https://doodates.com/llms-full.txt).

## How it compares

- [DooDates vs Doodle](https://doodates.com/en/vs/doodle)
- [DooDates vs Framadate](https://doodates.com/en/vs/framadate)
- [DooDates vs QuickPoll](https://doodates.com/en/vs/quickpoll)

## Guides

Practical guides by event type (team meeting, association, sports, wedding, trip…):
[English](https://doodates.com/en/guides) · [Français](https://doodates.com/guides) · [Español](https://doodates.com/es/guides)

## About

Published by NAJUIA — [about](https://doodates.com/en/about). Privacy: [policy](https://doodates.com/docs/privacy).
Questions or feedback: use the contact link on [doodates.com](https://doodates.com/en).

---
<!-- Source of truth: Docs/public-repo/README.md in the DooDates repository. Edit there first. -->
