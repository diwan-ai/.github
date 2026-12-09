# AGENTS.md: Diwan organisation profile

This file is for AI coding agents (and people) who work in this repo.

## What this repo is

Diwan (ديوان) is an open-source community project: the open record of Arabic and MENA AI (models, datasets, benchmarks, packages, agent skills, plugins and MCP servers), plus the Agent-Ready Index, a monthly public score of how ready MENA companies and governments are for AI agents. Data is CC0, code is MIT.

This is the special `.github` repo of the `diwan-ai` GitHub org. It holds the org profile page, the manifesto and the rules for how Diwan is run. It has no code.

- Org: https://github.com/diwan-ai
- Website (coming): https://diwan-ai.github.io
- Diwan directory: https://github.com/diwan-ai/diwan
- Agent-Ready Index: https://github.com/diwan-ai/agent-ready-index

## Folder layout

| Path | What it is |
|---|---|
| `profile/README.md` | The org profile. GitHub shows it on github.com/diwan-ai. Arabic first, then English, in one file. |
| `profile/MANIFESTO.ar.md`, `profile/MANIFESTO.en.md` | The manifesto (Arabic, English). |
| `profile/assets/` | Images for the profile. |
| `GOVERNANCE.md`, `GOVERNANCE.en.md` | How Diwan is run: roles, decisions, maintainers (Arabic, English). |
| `CODEOWNERS` | Who reviews changes. |
| `LICENSE` | MIT. |

## Build and test

There is nothing to build. Check your Markdown before you commit:

- every link works;
- the Arabic part sits inside `<div dir="rtl">` where the file mixes both languages;
- the Arabic and English texts say the same thing.

## Rules for AI agents

1. **Arabic first.** `X.md` is the Arabic file and `X.en.md` is the English file (the manifesto uses `.ar.md` and `.en.md`). In `profile/README.md`, the Arabic text comes first. Change both languages together.
2. **Every public text is bilingual.** Never add an English-only or Arabic-only page.
3. **"Official" needs proof.** Call something official only with proof from the owner's own domain or org. No vote can change this rule (see GOVERNANCE).
4. **No guessed data.** Never invent numbers, names, partners or dates. Every claim must be true today.
5. **Rule changes wait.** Changes to the governance rules stay open for 72 hours (see GOVERNANCE.en.md).
6. **Images.** Say in the alt text when an image is AI-generated.
7. **Simple words.** Short sentences, plain words, no marketing words.
