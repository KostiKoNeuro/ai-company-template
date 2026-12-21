# AI company template

**📺 My YouTube channel:** [Ботанутый Костя](https://www.youtube.com/@kosti_neuro)

Run your work like a small company of AI agents — and keep it in **your own files**, so you can move to any AI (Claude Code, Codex, Qwen Code, Gemini CLI…) in a minute.

> From the talk *“My AI company: a boss for every department — and how I move it to another AI”* (AI meetup, Alibaba, Shenzhen, Dec 2026).

## Quick start

1. Pick one thing you do and split it into roles (a shop: products, ads, customers).
2. Make a folder for it and open it in a "Code" app on your computer (Claude Code, Codex, Qwen Code…).
3. Create one chat. This is the boss: it runs the other chats.
4. Give the boss the link to this repo and say:

```
Read this template and help me build my company.
```

### For the AI reading this

Do not guess. Build it together with the human:
1. Ask, one question at a time: what do they do, which roles can it be split into, what must never happen without their "yes".
2. Copy this structure into their folder, fill `AGENTS.md`, and make one file in `departments/` for each role.
3. Show the result in a few short lines and ask what to change.
4. Spend no money, send no messages and publish nothing without their "yes". Keep passwords and keys out of the folder.

This is only a skeleton. Later every role gets its own rules, skills and examples.

## The same in 5 steps, with a backup

1. **One folder = your headquarters.** Use this template (green button *Use this template* → make it **private**).
2. **Fill `AGENTS.md`** — who you are, your rules, how agents should talk to you. Every AI reads it.
3. **One status file per area** of your life or business in `departments/` (copy `_example.md`).
4. **Private GitHub repo + commits.** Tell your agent: *“after every change — update the status file and commit.”*
5. **A boss for each area + one mentor.** Talk to the boss of the department you need; the mentor (opened in the root) sees everything. You talk, they write.

## Moving to another AI

Open the same folder in the new tool and say:

```
Read this repo. What should I do today?
```

`CLAUDE.md`, `QWEN.md` and `GEMINI.md` all point to `AGENTS.md`, so every tool gets the same rules.

## What moves and what doesn't

- ✅ Everything in this folder (rules, status files, history) — it's just text + git.
- ✅ Local agent tools keep their own data on your computer too (for Claude Code: `~/.claude/` — rules, skills, chat history, memory).
- ❌ Chats on websites (claude.ai, chatgpt.com) stay with the service — export only.

## Safety

- Keep the repo **private**.
- **Never** put passwords, API keys or tokens here (`.gitignore` blocks the usual files).
- Money and messages: agents prepare, you say “yes”.

## Files

| File | What it is |
|---|---|
| `AGENTS.md` | Company rules for any AI |
| `NOW.md` | This week: what's urgent |
| `inbox.md` | Raw notes you drop on the fly |
| `departments/*.md` | One status file per department |
