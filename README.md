# GBP Optimizer (free AI skill)

A free, open-source skill that turns your AI assistant into a Google Business Profile writer for small businesses: shops, restaurants, salons, clinics, studios, any business with real customers in a real place.

Google removed public Q&A from most profiles and now answers customer questions with an AI "Ask" button on Maps. That AI reads your profile. If the profile is thin, it has nothing to say about you. This skill fills every field properly.

Give it a business name and a few facts. It will write:

- The **name and categories**, with the rules that keep the profile from getting suspended
- A **description** up to 750 characters, with what, who and where in the part that shows first
- **Services and products** in the words customers search for
- **Attributes and hours**, including festival and holiday hours
- A **photo shot list** the owner can do with a phone this week
- **4 first posts**, one per week, each with one button
- A **review request** that follows Google's rules (same message for everyone, no rewards)

Everything comes in one **copy-paste Profile Pack** (HTML): press COPY next to a field, paste it into the profile, press Save. Character counts are shown next to every field.

It also ignores **14 myths** that waste time or get profiles suspended (keywords in the business name, review gating, posting every day, stock photos).

Works well after the free [local-marketing-audit](https://github.com/Nishan0879/local-marketing-audit) skill: run the audit, then let this skill fix the profile findings.

## Install

**Claude (claude.ai or Claude Code)**
1. Download this repo as a ZIP (green "Code" button, then "Download ZIP").
2. In Claude, add it as a custom skill from your settings (upload the ZIP). In Claude Code, copy the folder into `~/.claude/skills/`.
3. Ask: "Optimize the Google Business Profile for [business name], [city]".

**Other assistants (ChatGPT, Gemini, Codex)**
Upload `SKILL.md`, `references/fields.md`, `references/myths.md` and `assets/profile-pack-template.html`, then say: "Follow SKILL.md and write the profile for [business]".

Web access helps it check the current profile and competitors. Without it, the skill works from what you tell it.

## Files

```
SKILL.md                             how to build the pack, rules and checklist
references/fields.md                 every profile field: limits, rules, examples
references/myths.md                  14 myths and bad advice to ignore
assets/profile-pack-template.html    the Profile Pack design
examples/example-profile-pack.html   a filled-in pack for a fictional bag shop
```

## Rules the skill follows

- The business name is the real name, nothing added
- Never invents facts, reviews, awards or prices
- Never suggests fake or rewarded reviews, review gating or fake addresses
- Writes the text, never signs in to or edits a live profile

## Feedback

Run it on your business and share the result. Open an issue with fields or myths you'd add.

Made by [@Nishan0879](https://x.com/Nishan0879). MIT licence.
